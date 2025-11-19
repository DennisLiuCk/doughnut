# 第四部分：REST API 設計 🌐

## 4.1 RESTful API 基礎

### 什麼是 REST？

**REST** (Representational State Transfer) = 表述性狀態轉移

**核心原則**：
- 使用 HTTP 方法表達操作
- 資源導向的 URL 設計
- 無狀態通訊
- 統一介面

### HTTP 方法與 CRUD 對應

| HTTP 方法 | CRUD 操作 | 範例 | 說明 |
|-----------|----------|------|------|
| GET | Read | `GET /api/notes/123` | 獲取資源 |
| POST | Create | `POST /api/notes` | 建立資源 |
| PUT | Update (完全) | `PUT /api/notes/123` | 完全替換資源 |
| PATCH | Update (部分) | `PATCH /api/notes/123/title` | 部分更新資源 |
| DELETE | Delete | `DELETE /api/notes/123` | 刪除資源 |

### URL 設計原則

```
✅ 好的設計：
GET    /api/notes              # 取得所有筆記
GET    /api/notes/123          # 取得特定筆記
POST   /api/notes              # 建立筆記
PATCH  /api/notes/123/title    # 更新標題
DELETE /api/notes/123          # 刪除筆記

❌ 不好的設計：
GET  /api/getNotes             # 動詞冗餘
POST /api/notes/create         # 動詞冗餘
GET  /api/note-123             # ID 應該用路徑參數
```

## 4.2 Controller 設計模式

### 基本結構

```java
// 檔案：controllers/NoteController.java:57
@RestController              // ① 標記為 REST 控制器
@SessionScope                // ② 會話作用域
@RequestMapping("/api/notes") // ③ 基礎路徑
class NoteController {
    
    // ④ 依賴注入
    private final NoteService noteService;
    private final UserModel currentUser;

    // ⑤ 建構子注入
    public NoteController(NoteService noteService, UserModel currentUser) {
        this.noteService = noteService;
        this.currentUser = currentUser;
    }

    // ⑥ GET 端點
    @GetMapping("/{note}")
    public NoteRealm showNote(@PathVariable("note") Note note) {
        currentUser.assertReadAuthorization(note);
        return note.toNoteRealm(currentUser.getEntity());
    }

    // ⑦ POST 端點
    @PostMapping("/create")
    @Transactional
    public RedirectToNoteResponse createNote(
            @Valid @RequestBody NoteCreationDTO noteCreation) {
        Note note = noteService.createNote(noteCreation, currentUser);
        return new RedirectToNoteResponse(note.getId());
    }

    // ⑧ PATCH 端點
    @PatchMapping("/{note}/title")
    public NoteRealm updateTitle(
            @PathVariable("note") Note note,
            @Valid @RequestBody NoteUpdateTitleDTO dto) {
        currentUser.assertAuthorization(note);
        note.setTitle(dto.getNewTitle());
        noteService.save(note);
        return note.toNoteRealm(currentUser.getEntity());
    }
}
```

### 參數綁定

#### @PathVariable - 路徑變數

```java
// URL: /api/notes/123
@GetMapping("/notes/{id}")
public Note getNote(@PathVariable Integer id) {
    return noteService.findById(id);
}

// 多個路徑變數
// URL: /api/notebooks/10/notes/123
@GetMapping("/notebooks/{notebookId}/notes/{noteId}")
public Note getNote(
        @PathVariable Integer notebookId,
        @PathVariable Integer noteId) {
    return noteService.findByNotebookAndId(notebookId, noteId);
}
```

#### @RequestParam - 查詢參數

```java
// URL: /api/notes/search?keyword=java&limit=10
@GetMapping("/search")
public List<Note> search(
        @RequestParam String keyword,
        @RequestParam(defaultValue = "10") Integer limit) {
    return noteService.search(keyword, limit);
}

// 可選參數
@GetMapping("/notes")
public List<Note> listNotes(
        @RequestParam(required = false) String sortBy) {
    if (sortBy != null) {
        return noteService.findAllSorted(sortBy);
    }
    return noteService.findAll();
}
```

#### @RequestBody - 請求體

```java
// HTTP Body: {"newTitle": "My Note", "wikidataId": "Q123"}
@PostMapping("/notes")
public Note createNote(@RequestBody NoteCreationDTO dto) {
    return noteService.createNote(dto);
}
```

## 4.3 DTO 模式（Data Transfer Object）

### 為什麼需要 DTO？

**Entity（實體）vs DTO（資料傳輸物件）**：

```java
// ❌ 直接暴露 Entity 的問題
@GetMapping("/users/{id}")
public User getUser(@PathVariable Integer id) {
    return userRepository.findById(id).get();
    // 問題：
    // 1. 暴露所有欄位（包括密碼、內部 ID）
    // 2. 可能觸發延遲載入（N+1 問題）
    // 3. 循環參照問題（User -> Ownership -> User）
}

// ✅ 使用 DTO
@GetMapping("/users/{id}")
public UserDTO getUser(@PathVariable Integer id) {
    User user = userRepository.findById(id).get();
    return new UserDTO(user);  // 只包含需要的欄位
}
```

### DTO 設計範例

#### Request DTO（輸入）

```java
// 檔案：controllers/dto/NoteCreationDTO.java
public class NoteCreationDTO extends NoteUpdateTitleDTO {
    @Pattern(regexp = "^$|Q\\d+", message = "Wikidata ID 必須是 Q 開頭的數字")
    private String wikidataId;
    
    // Getters and Setters
}

// 基礎類別
public class NoteUpdateTitleDTO {
    @Size(min = 1, max = 150)
    @NotNull
    private String newTitle;
}
```

#### Response DTO（輸出）

```java
// 檔案：controllers/dto/NoteRealm.java
@JsonPropertyOrder({"id", "note", "fromBazaar", "children"})
public class NoteRealm {
    @NotNull
    private Note note;
    
    private List<Note> inboundReferences;
    private Boolean fromBazaar;
    
    // 從 Entity 建立 DTO
    public NoteRealm(Note note) {
        this.note = note;
    }
}
```

## 4.4 請求驗證

### Bean Validation 註解

```java
public class NoteCreationDTO {
    @NotNull                   // 不能為 null
    @NotBlank                  // 不能為空字串
    @Size(min = 1, max = 150)  // 長度限制
    private String newTitle;
    
    @Pattern(regexp = "^$|Q\\d+")  // 正則表達式
    private String wikidataId;
    
    @Email                     // 郵箱格式
    private String email;
    
    @Min(0) @Max(100)         // 數值範圍
    private Integer percentage;
}
```

### 在 Controller 中使用

```java
@PostMapping("/notes")
public Note createNote(@Valid @RequestBody NoteCreationDTO dto) {
    // @Valid 觸發驗證，如果失敗會拋出 MethodArgumentNotValidException
    return noteService.createNote(dto);
}
```

### 自訂驗證器

```java
// 1. 定義註解
@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = MultipartFileValidator.class)
public @interface ValidateMultipartFile {
    String message() default "無效的檔案";
    String[] allowedTypes();
    long maxSize() default 10 * 1024 * 1024;  // 10MB
    
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// 2. 實作驗證器
public class MultipartFileValidator 
    implements ConstraintValidator<ValidateMultipartFile, MultipartFile> {
    
    private String[] allowedContentTypes;
    private long maxFileSize;
    
    @Override
    public void initialize(ValidateMultipartFile annotation) {
        this.allowedContentTypes = annotation.allowedTypes();
        this.maxFileSize = annotation.maxSize();
    }
    
    @Override
    public boolean isValid(MultipartFile file, ConstraintValidatorContext context) {
        if (file == null || file.isEmpty()) {
            return true;
        }
        
        // 檢查檔案大小
        if (file.getSize() > maxFileSize) {
            context.disableDefaultConstraintViolation();
            context.buildConstraintViolationWithTemplate(
                "檔案大小不能超過 " + (maxFileSize / 1024 / 1024) + "MB")
                .addConstraintViolation();
            return false;
        }
        
        // 檢查檔案類型
        String contentType = file.getContentType();
        if (!Arrays.asList(allowedContentTypes).contains(contentType)) {
            context.disableDefaultConstraintViolation();
            context.buildConstraintViolationWithTemplate(
                "不支援的檔案類型: " + contentType)
                .addConstraintViolation();
            return false;
        }
        
        return true;
    }
}

// 3. 使用
public class AudioUploadDTO {
    @ValidateMultipartFile(
        maxSize = 20 * 1024 * 1024,
        allowedTypes = {"audio/mpeg", "audio/wav"}
    )
    private MultipartFile uploadAudioFile;
}
```

## 4.5 異常處理與錯誤回應

### 全域異常處理器

```java
// 檔案：configs/CustomRestExceptionHandler.java
@ControllerAdvice  // ⭐ 全域控制器增強
@Order(Ordered.HIGHEST_PRECEDENCE)
public class CustomRestExceptionHandler extends ResponseEntityExceptionHandler {
    
    // 處理驗證異常
    @ExceptionHandler({BindException.class})
    public ResponseEntity<Object> handleBindException(BindException ex) {
        ApiError apiError = new ApiError("驗證錯誤", ApiError.ErrorType.BINDING_ERROR);
        
        // 收集所有欄位錯誤
        for (FieldError error : ex.getBindingResult().getFieldErrors()) {
            apiError.add(error.getField(), error.getDefaultMessage());
        }
        
        return new ResponseEntity<>(apiError, HttpStatus.BAD_REQUEST);
    }
    
    // 處理業務異常
    @ExceptionHandler(ApiException.class)
    public ResponseEntity<ApiError> handleApiException(ApiException exception) {
        HttpStatus status = mapErrorTypeToStatus(exception.getErrorType());
        return ResponseEntity.status(status).body(exception.getErrorBody());
    }
}
```

### 標準化錯誤回應

```java
// 檔案：controllers/dto/ApiError.java
public class ApiError {
    private final String message;
    private final Map<String, String> errors;
    private final ErrorType errorType;
    
    public enum ErrorType {
        BINDING_ERROR,           // 驗證錯誤
        OPENAI_UNAUTHORIZED,     // OpenAI 認證失敗
        OPENAI_TIMEOUT,          // 超時
        ASSESSMENT_SERVICE_ERROR // 服務錯誤
    }
    
    public void add(String field, String message) {
        errors.put(field, message);
    }
}
```

**錯誤回應範例**：
```json
{
  "message": "驗證錯誤",
  "errorType": "BINDING_ERROR",
  "errors": {
    "newTitle": "標題長度必須在 1 到 150 之間",
    "wikidataId": "Wikidata ID 必須是 Q 開頭的數字"
  }
}
```

## 4.6 內容協商與回應格式

### JSON 序列化

```java
// 控制 JSON 欄位順序
@JsonPropertyOrder({"id", "title", "details", "createdAt"})
public class NoteDTO {
    private Integer id;
    private String title;
    
    @JsonIgnore  // 不序列化此欄位
    private String internalField;
    
    @JsonProperty("created_at")  // 自訂 JSON 欄位名稱
    private Timestamp createdAt;
}
```

### 檔案下載

```java
@GetMapping("/{notebook}/export")
public ResponseEntity<byte[]> downloadNotebook(
        @PathVariable Notebook notebook) {
    
    byte[] zipBytes = notebookExportService.exportAsZip(notebook);
    
    return ResponseEntity.ok()
        .header(HttpHeaders.CONTENT_DISPOSITION, 
                "attachment; filename=\"notebook.zip\"")
        .header(HttpHeaders.CONTENT_TYPE, "application/zip")
        .body(zipBytes);
}
```

### 檔案上傳

```java
@PostMapping(value = "/upload", 
             consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
public void uploadFile(@RequestParam("file") MultipartFile file) {
    imageService.saveImage(file);
}
```

## 4.7 實際範例：完整的 CRUD API

```java
@RestController
@RequestMapping("/api/notebooks")
public class NotebookController {
    private final NotebookService notebookService;
    private final UserModel currentUser;

    // 1. 列出所有筆記本（READ）
    @GetMapping("")
    public List<NotebookDTO> listNotebooks() {
        return notebookService.findByUser(currentUser.getEntity())
            .stream()
            .map(NotebookDTO::new)
            .collect(Collectors.toList());
    }

    // 2. 獲取單個筆記本（READ）
    @GetMapping("/{id}")
    public NotebookDTO getNotebook(@PathVariable Integer id) {
        Notebook notebook = notebookService.findById(id);
        currentUser.assertReadAuthorization(notebook);
        return new NotebookDTO(notebook);
    }

    // 3. 建立筆記本（CREATE）
    @PostMapping("")
    @Transactional
    public NotebookDTO createNotebook(
            @Valid @RequestBody NotebookCreationDTO dto) {
        Notebook notebook = notebookService.create(dto, currentUser);
        return new NotebookDTO(notebook);
    }

    // 4. 更新筆記本（UPDATE）
    @PatchMapping("/{id}")
    @Transactional
    public NotebookDTO updateNotebook(
            @PathVariable Integer id,
            @Valid @RequestBody NotebookUpdateDTO dto) {
        Notebook notebook = notebookService.findById(id);
        currentUser.assertAuthorization(notebook);
        notebookService.update(notebook, dto);
        return new NotebookDTO(notebook);
    }

    // 5. 刪除筆記本（DELETE）
    @DeleteMapping("/{id}")
    @Transactional
    public void deleteNotebook(@PathVariable Integer id) {
        Notebook notebook = notebookService.findById(id);
        currentUser.assertAuthorization(notebook);
        notebookService.delete(notebook);
    }
}
```

## 下一步

👉 [第五部分：測試策略與實踐](05-testing.md)

你將學習：
- 測試框架的使用
- 測試資料建構器模式
- 整合測試與單元測試
- Mock 策略
