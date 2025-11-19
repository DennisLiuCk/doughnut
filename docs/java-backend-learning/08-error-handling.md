# 第八部分：異常處理與錯誤管理 ⚠️

## 8.1 自訂異常階層

### 基礎異常類別

```java
// 檔案：exceptions/ApiException.java
public class ApiException extends RuntimeException {
    private final ApiError apiError;
    
    public ApiException(String originalMessage, ApiError.ErrorType type, String message) {
        super(originalMessage);
        apiError = new ApiError(message, type);
        apiError.add("_originalMessage", getMessage());
    }
}
```

### 特定異常

```java
public class OpenAiUnauthorizedException extends ApiException {
    public OpenAiUnauthorizedException(String message) {
        super(message, ApiError.ErrorType.OPENAI_UNAUTHORIZED, 
              "The OpenAI request was not Authorized.");
    }
}

public class UnexpectedNoAccessRightException extends Exception {
    // 授權失敗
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
