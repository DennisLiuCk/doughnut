# 第四部分：REST API 設計 🌐

## 4.1 RESTful API 基礎

### 深入理解：HTTP 協議

在學習 REST API 之前，我們需要先理解 HTTP 協議的基礎。

#### 什麼是 HTTP？

**HTTP** (HyperText Transfer Protocol) = 超文本傳輸協定

- 客戶端與伺服器之間的通訊協定
- 無狀態協定（每個請求都是獨立的）
- 基於請求-回應模式

**HTTP 請求的結構**：

```
POST /api/notes HTTP/1.1                    ← 請求行（方法 路徑 協定版本）
Host: example.com                           ← 請求標頭（Headers）
Content-Type: application/json
Authorization: Bearer token123
Content-Length: 45

{"title": "My Note", "details": "..."}      ← 請求主體（Body）
```

**HTTP 回應的結構**：

```
HTTP/1.1 201 Created                        ← 狀態行（協定版本 狀態碼 狀態訊息）
Content-Type: application/json              ← 回應標頭
Location: /api/notes/123
Content-Length: 78

{"id": 123, "title": "My Note", ...}        ← 回應主體
```

#### HTTP 方法的語意

| 方法 | 安全性 | 冪等性 | 說明 |
|------|--------|--------|------|
| GET | ✅ 安全 | ✅ 冪等 | 只讀取，不修改資料 |
| POST | ❌ | ❌ | 建立新資源，每次都產生新資源 |
| PUT | ❌ | ✅ 冪等 | 完全替換，多次執行結果相同 |
| PATCH | ❌ | ❌ | 部分更新，可能不冪等 |
| DELETE | ❌ | ✅ 冪等 | 刪除資源，刪除已刪除的資源不報錯 |

**什麼是冪等性（Idempotent）？**

多次執行相同的操作，結果都一樣。

```java
// ✅ PUT 是冪等的
PUT /api/notes/123
Body: {"title": "Updated Title"}

// 執行 1 次：note.title = "Updated Title"
// 執行 10 次：note.title 還是 "Updated Title"（結果相同）

// ❌ POST 不是冪等的
POST /api/notes
Body: {"title": "New Note"}

// 執行 1 次：建立 1 個 note
// 執行 10 次：建立 10 個 note（結果不同）
```

#### HTTP 狀態碼完整指南

**2xx - 成功**

| 狀態碼 | 名稱 | 使用時機 | 範例 |
|-------|------|---------|------|
| 200 | OK | GET、PUT、PATCH 成功 | 取得資源成功 |
| 201 | Created | POST 成功建立資源 | 建立筆記成功 |
| 204 | No Content | DELETE 成功，無回應內容 | 刪除資源成功 |

**3xx - 重定向**

| 狀態碼 | 名稱 | 使用時機 |
|-------|------|---------|
| 301 | Moved Permanently | 資源永久移動到新位置 |
| 302 | Found | 臨時重定向 |
| 304 | Not Modified | 資源未修改，使用快取 |

**4xx - 客戶端錯誤**

| 狀態碼 | 名稱 | 使用時機 | 範例 |
|-------|------|---------|------|
| 400 | Bad Request | 請求格式錯誤 | JSON 格式錯誤 |
| 401 | Unauthorized | 未認證 | 沒有提供 Token |
| 403 | Forbidden | 已認證但無權限 | 沒有刪除權限 |
| 404 | Not Found | 資源不存在 | Note ID 不存在 |
| 409 | Conflict | 資源衝突 | WikidataId 重複 |
| 422 | Unprocessable Entity | 驗證失敗 | 標題長度超過限制 |
| 429 | Too Many Requests | 請求過於頻繁 | Rate limit 超過 |

**5xx - 伺服器錯誤**

| 狀態碼 | 名稱 | 使用時機 |
|-------|------|---------|
| 500 | Internal Server Error | 伺服器內部錯誤 |
| 502 | Bad Gateway | 上游伺服器錯誤 |
| 503 | Service Unavailable | 服務暫時不可用 |
| 504 | Gateway Timeout | 上游伺服器超時 |

**專案中的實際使用**：

```java
@RestController
public class NoteController {

    // 200 OK
    @GetMapping("/{note}")
    public NoteRealm showNote(@PathVariable Note note) {
        return note.toNoteRealm(currentUser);  // 預設回傳 200
    }

    // 201 Created
    @PostMapping("/create")
    @ResponseStatus(HttpStatus.CREATED)
    public RedirectToNoteResponse createNote(@RequestBody NoteCreationDTO dto) {
        Note note = noteService.createNote(dto);
        return new RedirectToNoteResponse(note.getId());
    }

    // 204 No Content
    @DeleteMapping("/{note}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deleteNote(@PathVariable Note note) {
        noteService.delete(note);
    }

    // 404 Not Found - 自動處理
    @GetMapping("/{id}")
    public Note getNote(@PathVariable Integer id) {
        return noteRepository.findById(id)
            .orElseThrow(() -> new ResponseStatusException(
                HttpStatus.NOT_FOUND, "Note not found"));
    }
}
```

### 什麼是 REST？

**REST** (Representational State Transfer) = 表述性狀態轉移

REST 是一種**架構風格**，不是協定或標準。

#### REST 的六大約束

```
1. 客戶端-伺服器分離 (Client-Server)
   ↓
   前端和後端獨立開發、部署

2. 無狀態 (Stateless)
   ↓
   每個請求包含所有必要資訊
   伺服器不儲存客戶端狀態

3. 可快取 (Cacheable)
   ↓
   回應可以標記為可快取或不可快取

4. 統一介面 (Uniform Interface)
   ↓
   使用標準 HTTP 方法
   資源導向的 URL

5. 分層系統 (Layered System)
   ↓
   可以有多層代理、負載均衡器

6. 按需程式碼（可選）(Code on Demand)
   ↓
   伺服器可以傳送可執行程式碼（如 JavaScript）
```

#### 資源導向設計

REST 的核心思想：**一切都是資源**

```
資源（Resource）        表述（Representation）     操作（Operation）
──────────────        ─────────────────        ─────────────
筆記 (Note)           JSON/XML                GET, POST, PUT...
使用者 (User)          JSON                    GET, PATCH...
筆記本 (Notebook)      JSON                    GET, POST...

每個資源有唯一的 URI：
/api/notes/123        ← 識別特定的筆記資源
/api/users/456        ← 識別特定的使用者資源
```

### HTTP 方法與 CRUD 對應

| HTTP 方法 | CRUD 操作 | 範例 | 說明 | 冪等性 |
|-----------|----------|------|------|-------|
| GET | Read | `GET /api/notes/123` | 獲取資源 | ✅ |
| POST | Create | `POST /api/notes` | 建立資源 | ❌ |
| PUT | Update (完全) | `PUT /api/notes/123` | 完全替換資源 | ✅ |
| PATCH | Update (部分) | `PATCH /api/notes/123/title` | 部分更新資源 | ❌ |
| DELETE | Delete | `DELETE /api/notes/123` | 刪除資源 | ✅ |

**詳細說明**：

```java
// GET - 獲取資源（安全、冪等）
GET /api/notes/123
回應：200 OK
{
  "id": 123,
  "title": "Java 學習筆記",
  "details": "..."
}

// POST - 建立資源（不冪等）
POST /api/notes
Body: {"title": "新筆記"}
回應：201 Created
Location: /api/notes/124
{
  "id": 124,
  "title": "新筆記"
}

// PUT - 完全替換（冪等）
PUT /api/notes/123
Body: {
  "title": "更新的標題",
  "details": "更新的內容",
  "wikidataId": "Q123"
}
回應：200 OK
// 必須提供所有欄位！缺少的欄位會被清空

// PATCH - 部分更新（通常不冪等）
PATCH /api/notes/123/title
Body: {"newTitle": "只更新標題"}
回應：200 OK
// 只更新指定的欄位

// DELETE - 刪除資源（冪等）
DELETE /api/notes/123
回應：204 No Content
// 再次 DELETE 同一個資源也回傳 204（或 404）
```

### URL 設計原則

#### 好的 API 設計範例

```
✅ 資源導向的設計：
GET    /api/notes              # 取得所有筆記（集合）
GET    /api/notes/123          # 取得特定筆記（單一資源）
POST   /api/notes              # 建立筆記
PUT    /api/notes/123          # 完全更新筆記
PATCH  /api/notes/123/title    # 更新標題
DELETE /api/notes/123          # 刪除筆記

GET    /api/notebooks/10/notes      # 取得 notebook 10 的所有 notes
POST   /api/notebooks/10/notes      # 在 notebook 10 中建立 note
GET    /api/users/5/notebooks       # 取得 user 5 的所有 notebooks
```

#### 不好的 API 設計範例

```
❌ 避免這些設計：
GET  /api/getNotes             # 動詞冗餘（GET 已經表示「獲取」）
POST /api/notes/create         # 動詞冗餘（POST 已經表示「建立」）
GET  /api/note-123             # ID 應該用路徑參數
POST /api/notes/123/delete     # 刪除應該用 DELETE 方法
GET  /api/notes/search?query=java  # 可以，但考慮 POST /api/notes/search

❌ RPC 風格（不是 REST）：
POST /api/createNote           # 面向操作，不是資源
POST /api/updateNoteTitle
POST /api/deleteNote
```

#### URL 設計的最佳實踐

**1. 使用名詞，不使用動詞**

```
✅ GET  /api/notes
❌ GET  /api/getAllNotes

✅ POST /api/notes
❌ POST /api/createNote
```

**2. 使用複數形式**

```
✅ GET /api/notes/123
❌ GET /api/note/123

✅ GET /api/users/456
❌ GET /api/user/456
```

**3. 使用階層關係表達資源關聯**

```
✅ GET /api/notebooks/10/notes          # notebook 10 的 notes
✅ GET /api/users/5/notebooks           # user 5 的 notebooks
✅ GET /api/circles/20/members          # circle 20 的 members
```

**4. 使用查詢參數進行篩選和分頁**

```
✅ GET /api/notes?status=active&limit=10&offset=0
✅ GET /api/notes?search=java&sort=createdAt&order=desc
✅ GET /api/notes?page=2&size=20
```

**5. API 版本管理**

```
方案 1：URL 版本（最常見）
✅ GET /api/v1/notes
✅ GET /api/v2/notes

方案 2：Header 版本
✅ GET /api/notes
   Header: Accept: application/vnd.myapi.v1+json

方案 3：查詢參數（不推薦）
❌ GET /api/notes?version=1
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
