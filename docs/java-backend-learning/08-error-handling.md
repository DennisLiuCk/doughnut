# 第八部分：異常處理與錯誤管理 ⚠️

## 為什麼需要異常處理？

```java
// ❌ 沒有異常處理
@GetMapping("/notes/{id}")
public Note getNote(@PathVariable Integer id) {
    Note note = noteRepository.findById(id).get();  // 如果不存在會爆炸！
    return note;
}
// 結果：500 Internal Server Error + 難看的錯誤訊息

// ✅ 有異常處理
@GetMapping("/notes/{id}")
public Note getNote(@PathVariable Integer id) {
    return noteRepository.findById(id)
        .orElseThrow(() -> new NotFoundException("Note not found"));
}
// 結果：404 Not Found + 友善的錯誤訊息
```

## 深入理解：Java 異常機制

### Java 異常的階層

```
                  Throwable
                      ↓
        ┌─────────────┴─────────────┐
        │                           │
     Error                      Exception
   (系統錯誤)                        ↓
   OutOfMemoryError     ┌───────────┴──────────┐
   StackOverflowError   │                      │
                   RuntimeException    Checked Exception
                   (非受檢異常)         (受檢異常)
                        ↓               ↓
                NullPointerException  IOException
                IllegalArgumentException SQLException
                ApiException          InterruptedException
```

### Checked vs Unchecked Exception

| 類型 | 繼承自 | 必須處理？ | 使用場景 | 範例 |
|------|--------|----------|---------|------|
| **Checked** | Exception | ✅ 是 | 可預期的錯誤 | IOException, SQLException |
| **Unchecked** | RuntimeException | ❌ 否 | 程式邏輯錯誤 | NullPointerException, ApiException |

```java
// Checked Exception - 必須 try-catch 或 throws
public void readFile() throws IOException {  // 必須宣告
    FileReader reader = new FileReader("file.txt");
}

// Unchecked Exception - 不需要宣告
public void processNote(Note note) {
    if (note == null) {
        throw new IllegalArgumentException("Note cannot be null");
    }
}
```

## 8.1 自訂異常階層

### 為什麼要自訂異常？

**原因 1：提供更多資訊**

```java
// ❌ 使用通用異常
throw new RuntimeException("Error occurred");  // 什麼錯誤？

// ✅ 使用自訂異常
throw new OpenAiUnauthorizedException("API key is invalid");  // 清楚知道是 OpenAI 認證問題
```

**原因 2：統一錯誤處理**

```java
// 可以統一處理所有 ApiException
@ExceptionHandler(ApiException.class)
public ResponseEntity<ApiError> handleApiException(ApiException ex) {
    return ResponseEntity.status(400).body(ex.getErrorBody());
}
```

### 專案中的異常階層

```
ApiException (基礎類別)
    ↓
    ├─ OpenAiUnauthorizedException    (OpenAI 認證失敗)
    ├─ OpenAiTimeoutException          (OpenAI 超時)
    ├─ WikidataServiceErrorException   (Wikidata 服務錯誤)
    └─ AssessmentServiceErrorException (評估服務錯誤)

UnexpectedNoAccessRightException (授權失敗)

DuplicateWikidataIdException (重複的 Wikidata ID)
```

### 基礎異常類別

```java
// 檔案：exceptions/ApiException.java
public class ApiException extends RuntimeException {
    private final ApiError apiError;

    public ApiException(String originalMessage,
                       ApiError.ErrorType type,
                       String userFriendlyMessage) {
        super(originalMessage);  // 給開發者看的
        apiError = new ApiError(userFriendlyMessage, type);  // 給使用者看的
        apiError.add("_originalMessage", getMessage());
    }

    public ApiError getErrorBody() {
        return apiError;
    }

    public ApiError.ErrorType getErrorType() {
        return apiError.getErrorType();
    }
}
```

### 特定異常

```java
// OpenAI 認證失敗
public class OpenAiUnauthorizedException extends ApiException {
    public OpenAiUnauthorizedException(String technicalMessage) {
        super(
            technicalMessage,  // 技術細節（給開發者）
            ApiError.ErrorType.OPENAI_UNAUTHORIZED,
            "The OpenAI request was not Authorized."  // 友善訊息（給使用者）
        );
    }
}

// OpenAI 超時
public class OpenAiTimeoutException extends ApiException {
    public OpenAiTimeoutException(String message) {
        super(
            message,
            ApiError.ErrorType.OPENAI_TIMEOUT,
            "The OpenAI service is taking too long to respond."
        );
    }
}

// 授權失敗（Checked Exception）
public class UnexpectedNoAccessRightException extends Exception {
    public UnexpectedNoAccessRightException() {
        super("You do not have permission to access this resource");
    }
}
```

### 何時拋出異常？

```java
@Service
public class NoteService {

    // ✅ 業務規則違反 → 拋出異常
    public Note createNote(NoteCreationDTO dto, User creator) {
        if (hasDuplicateWikidataId(dto.getWikidataId())) {
            throw new DuplicateWikidataIdException(
                "WikidataId " + dto.getWikidataId() + " already exists"
            );
        }

        // ... 建立 note
    }

    // ✅ 資源不存在 → 拋出異常
    public Note getNote(Integer id) {
        return noteRepository.findById(id)
            .orElseThrow(() -> new NotFoundException("Note not found: " + id));
    }

    // ✅ 權限不足 → 拋出異常
    public void deleteNote(Note note, User user) throws UnexpectedNoAccessRightException {
        if (!note.getCreator().equals(user)) {
            throw new UnexpectedNoAccessRightException();
        }
        noteRepository.delete(note);
    }

    // ❌ 不要用異常控制正常流程
    public boolean hasNote(Integer id) {
        try {
            noteRepository.findById(id).get();
            return true;
        } catch (NoSuchElementException e) {
            return false;  // 不好！用異常來判斷存在性
        }
    }

    // ✅ 使用 Optional
    public boolean hasNote(Integer id) {
        return noteRepository.findById(id).isPresent();
    }
}
```

## 8.2 全域異常處理器

### CustomRestExceptionHandler

```java
// 檔案：configs/CustomRestExceptionHandler.java
@ControllerAdvice
@Order(Ordered.HIGHEST_PRECEDENCE)
public class CustomRestExceptionHandler extends ResponseEntityExceptionHandler {
    
    @ExceptionHandler({BindException.class})
    public ResponseEntity<Object> handleBindException(BindException ex) {
        ApiError apiError = new ApiError("驗證錯誤", ApiError.ErrorType.BINDING_ERROR);
        
        for (FieldError error : ex.getBindingResult().getFieldErrors()) {
            apiError.add(error.getField(), error.getDefaultMessage());
        }
        
        return new ResponseEntity<>(apiError, HttpStatus.BAD_REQUEST);
    }
}
```

### ControllerSetup

```java
// 檔案：configs/ControllerSetup.java
@ControllerAdvice
public class ControllerSetup {
    
    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public String handleSystemException(HttpServletRequest req, Exception exception) {
        // 自動建立 GitHub Issue
        FailureReportFactory factory = new FailureReportFactory(...);
        factory.createUnlessAllowed();
        throw exception;
    }
    
    @ExceptionHandler(ApiException.class)
    public ResponseEntity<ApiError> handleApiException(ApiException exception) {
        HttpStatus status = mapErrorTypeToStatus(exception.getErrorType());
        return ResponseEntity.status(status).body(exception.getErrorBody());
    }
}
```

## 8.3 錯誤回應格式

### ApiError DTO

```java
// 檔案：controllers/dto/ApiError.java
public class ApiError {
    private final String message;
    private final Map<String, String> errors;  // 欄位級錯誤
    private final ErrorType errorType;
    
    public enum ErrorType {
        BINDING_ERROR,
        OPENAI_UNAUTHORIZED,
        OPENAI_TIMEOUT,
        OPENAI_SERVICE_ERROR,
        WIKIDATA_SERVICE_ERROR
    }
}
```

### 標準錯誤回應

```json
{
  "message": "驗證錯誤",
  "errorType": "BINDING_ERROR",
  "errors": {
    "newTitle": "標題長度必須在 1 到 150 之間",
    "wikidataId": "Wikidata ID 格式錯誤"
  }
}
```

## 8.4 日誌記錄

### Logback 配置

```xml
<!-- logback-spring.xml -->
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>
    
    <springProfile name="dev">
        <logger name="com.odde.doughnut" level="DEBUG"/>
        <logger name="org.springframework" level="INFO"/>
    </springProfile>
    
    <springProfile name="prod">
        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
        </root>
    </springProfile>
</configuration>
```

## 8.5 錯誤復原機制

### 優雅降級

```java
public Optional<byte[]> select(Integer noteId) {
    try {
        byte[] bytes = jdbcTemplate.queryForObject(sql, ...);
        return Optional.ofNullable(bytes);
    } catch (EmptyResultDataAccessException e) {
        return Optional.empty();  // 優雅處理
    }
}
```

### 失敗報告

```java
// 檔案：factoryServices/FailureReportFactory.java
public class FailureReportFactory {
    public void createUnlessAllowed() throws IOException {
        if (exception instanceof ResponseStatusException) return;
        if (exception instanceof UnexpectedNoAccessRightException) return;
        
        FailureReport failureReport = createFailureReport();
        Integer issueNumber = githubService.createGithubIssue(failureReport);
        saveFailureReport(failureReport);
    }
}
```

## 總結

恭喜！你已經完成了 Java 後端專案的完整學習之旅 🎉

**你學到了**：
1. 專案架構與分層設計
2. Spring Boot 核心概念
3. 資料持久化與 JPA
4. REST API 設計
5. 測試策略
6. 設計模式應用
7. 安全機制
8. 異常處理

**下一步建議**：
- 實作自己的專案
- 深入研究某個主題
- 閱讀 Spring 官方文件
- 參與開源專案

---

👈 [返回總目錄](README.md)
