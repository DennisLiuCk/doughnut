# 第一部分：專案概覽與架構 🏗️

## 1.1 專案基本資訊

### 這是什麼專案？

**專案名稱**：Doughnut Backend

**專案類型**：知識管理與間隔重複學習平台

**核心技術棧**：
- **Spring Boot**：3.4.11（最新穩定版本）
- **Java**：24（最新版本）
- **資料庫**：MySQL 9.4.0
- **快取/會話管理**：Redis
- **建構工具**：Gradle
- **資料庫遷移**：Flyway

### 專案的核心功能

1. **📝 筆記管理系統**
   - 層次化的筆記和筆記本組織
   - 支援 Markdown 格式
   - 與 Wikidata 整合，增強知識連結

2. **🧠 間隔重複學習**
   - 基於遺忘曲線的記憶追蹤演算法
   - 智慧複習排程
   - 學習進度追蹤

3. **🤖 AI 輔助功能**
   - 使用 OpenAI API 自動生成學習題目
   - AI 對話助手
   - 智慧筆記補全
   - 音訊轉錄

4. **👥 社交協作功能**
   - 圈子（學習小組）
   - 筆記本訂閱
   - 筆記本市集（Bazaar）
   - 證書系統

5. **📊 評估與認證**
   - 自動化測驗系統
   - 證書頒發
   - 學習成就追蹤

### 專案統計

- **Java 主程式檔案**：322 個
- **測試檔案**：131 個
- **控制器（API 端點）**：80+ 個
- **服務類別**：112 個
- **實體類別**：40+ 個
- **資料庫遷移檔案**：118 個
- **程式碼總行數**：約 30,000+ 行

## 1.2 專案結構詳解

### 目錄樹狀結構

```
backend/
├── src/main/java/com/odde/doughnut/
│   │
│   ├── DoughnutApplication.java          # ⭐ 應用程式入口點
│   │
│   ├── controllers/                      # 📡 控制器層（80 個檔案）
│   │   ├── NoteController.java          # 筆記相關 API
│   │   ├── NotebookController.java      # 筆記本 API
│   │   ├── UserController.java          # 使用者 API
│   │   ├── AiController.java            # AI 功能 API
│   │   ├── AssessmentController.java    # 評估 API
│   │   ├── CircleController.java        # 圈子 API
│   │   └── dto/                         # 資料傳輸物件（48 個）
│   │       ├── NoteCreationDTO.java
│   │       ├── UserDTO.java
│   │       └── ApiError.java
│   │
│   ├── services/                         # 🔧 服務層（112 個檔案）
│   │   ├── NoteService.java             # 筆記業務邏輯
│   │   ├── AssessmentService.java       # 評估服務
│   │   ├── NoteMotionService.java       # 筆記移動服務
│   │   ├── ai/                          # AI 服務（23 個檔案）
│   │   │   ├── AiQuestionGenerator.java
│   │   │   ├── ChatCompletionService.java
│   │   │   └── builder/
│   │   ├── graphRAG/                    # 圖檢索增強生成（30 個檔案）
│   │   │   ├── BreadthFirstSearchRAG.java
│   │   │   └── relationships/
│   │   ├── openAiApis/                  # OpenAI 整合（5 個檔案）
│   │   │   ├── OpenAiApiHandler.java
│   │   │   └── ApiExecutor.java
│   │   └── wikidataApis/                # Wikidata 整合（15 個檔案）
│   │
│   ├── entities/                         # 📦 實體層（40 個檔案）
│   │   ├── Note.java                    # 筆記實體
│   │   ├── User.java                    # 使用者實體
│   │   ├── Notebook.java                # 筆記本實體
│   │   ├── MemoryTracker.java           # 記憶追蹤器
│   │   ├── Circle.java                  # 圈子實體
│   │   ├── AssessmentAttempt.java       # 評估嘗試
│   │   ├── converters/                  # JPA 屬性轉換器（2 個）
│   │   │   └── MCQToJsonConverter.java
│   │   └── repositories/                # 資料存取層（29 個儲存庫）
│   │       ├── NoteRepository.java
│   │       ├── UserRepository.java
│   │       └── MemoryTrackerRepository.java
│   │
│   ├── configs/                          # ⚙️ 配置層（16 個檔案）
│   │   ├── ProductionConfiguration.java # 生產環境配置
│   │   ├── NonProductConfiguration.java # 測試環境配置
│   │   ├── CommonConfiguration.java     # 共用配置
│   │   ├── SwaggerConfig.java           # API 文件配置
│   │   ├── OpenAiApiConfig.java         # OpenAI API 配置
│   │   ├── CustomRestExceptionHandler.java # 全域異常處理
│   │   └── ControllerSetup.java         # 控制器設定
│   │
│   ├── models/                           # 🎯 領域模型（9 個檔案）
│   │   ├── UserModel.java               # 使用者模型
│   │   ├── Authorization.java           # 授權模型
│   │   ├── BazaarModel.java             # 市集模型
│   │   └── ImageBuilder.java            # 圖片建構器
│   │
│   ├── factoryServices/                  # 🏭 工廠服務
│   │   ├── ModelFactoryService.java     # 中央工廠服務
│   │   └── FailureReportFactory.java    # 失敗報告工廠
│   │
│   ├── algorithms/                       # 🧮 演算法層（9 個檔案）
│   │   ├── SpacedRepetitionAlgorithm.java # 間隔重複演算法
│   │   ├── ClozePatternCreator.java     # 填空題模式建立器
│   │   └── HtmlOrMarkdown.java          # HTML/Markdown 處理
│   │
│   ├── exceptions/                       # ⚠️ 異常定義（11 個檔案）
│   │   ├── ApiException.java            # API 異常基礎類別
│   │   ├── OpenAiUnauthorizedException.java
│   │   ├── UnexpectedNoAccessRightException.java
│   │   └── CyclicLinkDetectedException.java
│   │
│   ├── validators/                       # ✅ 驗證器（4 個檔案）
│   │   ├── ValidateNoteImage.java
│   │   ├── ValidateMultipartFile.java
│   │   └── MultipartFileValidator.java
│   │
│   └── testability/                      # 🧪 可測試性支援（5 個檔案）
│       ├── TestabilitySettings.java     # 測試設定
│       └── DBCleanerWorker.java         # 資料庫清理工具
│
├── src/main/resources/
│   ├── application.yml                   # ⭐ 應用程式配置檔案
│   ├── db/migration/                     # 📊 Flyway 資料庫遷移
│   │   ├── V10000063__baseline.sql      # 基準遷移
│   │   ├── V200000101__*.sql            # 增量遷移（100+ 個）
│   │   └── V200000201__*.sql
│   └── logback-spring.xml                # 日誌配置
│
├── src/test/java/                        # 🧪 測試程式碼（131 個檔案）
│   ├── controllers/                      # 控制器測試
│   ├── services/                         # 服務測試
│   ├── entities/                         # 實體測試
│   └── testability/                      # 測試輔助工具（33 個建構器）
│       ├── MakeMe.java                   # 測試資料建構器工廠
│       ├── builders/                     # 實體建構器
│       └── OpenAIChatCompletionMock.java # OpenAI Mock
│
├── build.gradle                          # Gradle 建構檔案
└── gradle/
    └── libs.versions.toml                # 依賴版本管理
```

### 檔案位置快速參考

| 功能 | 檔案路徑 |
|------|---------|
| 應用程式入口 | `DoughnutApplication.java:25` |
| 筆記 API | `controllers/NoteController.java:57` |
| 筆記服務 | `services/NoteService.java:12` |
| 筆記實體 | `entities/Note.java:40` |
| 筆記儲存庫 | `entities/repositories/NoteRepository.java:13` |
| 全域異常處理 | `configs/CustomRestExceptionHandler.java:18` |
| 安全配置（生產） | `configs/ProductionConfiguration.java:14` |
| 測試資料建構器 | `testability/MakeMe.java:20` |

## 1.3 分層架構模式

### 什麼是分層架構？

分層架構是一種將應用程式組織成多個邏輯層的設計模式。每一層都有特定的職責，並且只能與相鄰的層進行互動。

### 本專案的三層架構

```
┌─────────────────────────────────────────────────────────────────┐
│                   表現層 (Presentation Layer)                    │
│                                                                   │
│  ► 職責：處理 HTTP 請求和回應                                   │
│  ► 元件：Controllers + DTOs                                      │
│  ► 檔案位置：controllers/                                        │
│  ► 技術：@RestController, @RequestMapping, @GetMapping...        │
│                                                                   │
│  範例：NoteController 接收前端請求，呼叫服務層處理               │
└─────────────────────────────────────────────────────────────────┘
                              ↓ 呼叫服務
┌─────────────────────────────────────────────────────────────────┐
│                  業務邏輯層 (Business Logic Layer)               │
│                                                                   │
│  ► 職責：實作業務規則，編排操作流程                             │
│  ► 元件：Services + Models + Algorithms                         │
│  ► 檔案位置：services/, models/, algorithms/                    │
│  ► 技術：@Service, @Transactional                               │
│                                                                   │
│  範例：NoteService 包含建立筆記、驗證規則等業務邏輯             │
└─────────────────────────────────────────────────────────────────┘
                              ↓ 呼叫資料層
┌─────────────────────────────────────────────────────────────────┐
│                   資料存取層 (Data Access Layer)                 │
│                                                                   │
│  ► 職責：與資料庫互動，資料持久化                               │
│  ► 元件：Entities + Repositories                                │
│  ► 檔案位置：entities/, entities/repositories/                  │
│  ► 技術：@Entity, JpaRepository, @Query                         │
│                                                                   │
│  範例：NoteRepository 提供資料庫查詢方法                         │
└─────────────────────────────────────────────────────────────────┘
                              ↓ 存取
                        ┌──────────────┐
                        │   MySQL DB   │
                        └──────────────┘
```

### 實際程式碼範例

讓我們看看一個完整的請求流程：

**場景**：使用者想要建立一個新筆記

#### 1️⃣ 表現層（Controller）

```java
// 檔案：controllers/NoteController.java
@RestController
@SessionScope
@RequestMapping("/api/notes")
class NoteController {
    private final NoteService noteService;      // 注入服務層
    private final UserModel currentUser;

    // 建構子注入
    public NoteController(NoteService noteService, UserModel currentUser) {
        this.noteService = noteService;
        this.currentUser = currentUser;
    }

    /**
     * HTTP POST /api/notes/create
     *
     * 職責：
     * 1. 接收 HTTP 請求
     * 2. 驗證輸入資料（@Valid）
     * 3. 呼叫服務層處理業務邏輯
     * 4. 回傳 HTTP 回應
     */
    @PostMapping("/create")
    @Transactional
    public RedirectToNoteResponse createNote(
            @Valid @RequestBody NoteCreationDTO noteCreation)
            throws UnexpectedNoAccessRightException {

        // 委派給服務層處理
        Note note = noteService.createNote(noteCreation, currentUser);

        // 回傳結果
        return new RedirectToNoteResponse(note.getId());
    }
}
```

#### 2️⃣ 業務邏輯層（Service）

```java
// 檔案：services/NoteService.java
@Service
public class NoteService {
    private final NoteRepository noteRepository;  // 注入資料層
    private final EntityManager entityManager;

    public NoteService(NoteRepository noteRepository, EntityManager entityManager) {
        this.noteRepository = noteRepository;
        this.entityManager = entityManager;
    }

    /**
     * 建立筆記的業務邏輯
     *
     * 職責：
     * 1. 驗證業務規則（例如：檢查重複的 WikidataId）
     * 2. 建立和初始化實體
     * 3. 呼叫資料層儲存
     */
    public Note createNote(NoteCreationDTO dto, UserModel user) {
        // 業務規則驗證
        if (hasDuplicateWikidataId(dto.getWikidataId())) {
            throw new DuplicateWikidataIdException();
        }

        // 建立實體
        Note note = new Note();
        note.setTitle(dto.getNewTitle());
        note.setCreator(user.getEntity());
        note.setCreatedAt(new Timestamp(System.currentTimeMillis()));

        // 儲存到資料庫
        return noteRepository.save(note);
    }

    public boolean hasDuplicateWikidataId(String wikidataId) {
        if (Strings.isEmpty(wikidataId)) {
            return false;
        }
        List<Note> existing = noteRepository.findByWikidataId(wikidataId);
        return !existing.isEmpty();
    }
}
```

#### 3️⃣ 資料存取層（Repository）

```java
// 檔案：entities/repositories/NoteRepository.java
public interface NoteRepository extends CrudRepository<Note, Integer> {

    /**
     * 根據 WikidataId 查詢筆記
     *
     * 職責：
     * 1. 定義資料存取方法
     * 2. Spring Data JPA 自動產生實作
     */
    @Query("SELECT n FROM Note n WHERE n.wikidataId = :wikidataId")
    List<Note> findByWikidataId(@Param("wikidataId") String wikidataId);

    // Spring Data JPA 繼承的基本方法：
    // save(), findById(), findAll(), delete() 等
}
```

#### 4️⃣ 實體類別（Entity）

```java
// 檔案：entities/Note.java
@Entity
@Table(name = "note")
public class Note {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    @Column(name = "topic_constructor", length = 150)
    private String title;

    @Column(name = "wikidata_id", length = 20)
    private String wikidataId;

    @ManyToOne
    @JoinColumn(name = "creator_id")
    private User creator;

    @Column(name = "created_at")
    private Timestamp createdAt;

    // Getters and Setters...
}
```

### 為什麼要分層？（初學者必讀）

#### ✅ 優點 1：關注點分離（Separation of Concerns）

每一層只做自己的事：
- **Controller**：只管 HTTP 請求/回應，不知道資料如何儲存
- **Service**：只管業務邏輯，不知道請求從哪來，也不知道資料庫細節
- **Repository**：只管資料存取，不知道業務規則

**實際好處**：
```java
// ❌ 不好的做法：Controller 直接存取資料庫
@RestController
public class BadNoteController {
    @Autowired NoteRepository noteRepository;

    @PostMapping("/notes")
    public Note createNote(@RequestBody NoteDTO dto) {
        // 所有邏輯混在一起，難以維護
        Note note = new Note();
        note.setTitle(dto.getTitle());
        // 如果需要檢查重複的 WikidataId，程式碼會變得很亂
        // 如果需要發送通知，程式碼會變得更亂
        return noteRepository.save(note);
    }
}

// ✅ 好的做法：分層處理
@RestController
public class GoodNoteController {
    @Autowired NoteService noteService;  // 只依賴服務層

    @PostMapping("/notes")
    public Note createNote(@RequestBody NoteDTO dto) {
        return noteService.createNote(dto);  // 業務邏輯在 Service 中
    }
}
```

#### ✅ 優點 2：可測試性（Testability）

每一層可以獨立測試：

```java
// 測試 Service 層，不需要啟動 Web 伺服器
@Test
void testNoteService() {
    // Mock Repository
    NoteRepository mockRepo = mock(NoteRepository.class);
    NoteService service = new NoteService(mockRepo, entityManager);

    // 測試業務邏輯
    Note note = service.createNote(dto, user);

    // 驗證結果
    verify(mockRepo).save(any(Note.class));
}

// 測試 Repository 層，不需要業務邏輯
@DataJpaTest
class NoteRepositoryTest {
    @Autowired NoteRepository repository;

    @Test
    void testFindByWikidataId() {
        // 直接測試資料庫查詢
        List<Note> notes = repository.findByWikidataId("Q123");
        assertThat(notes, hasSize(1));
    }
}
```

#### ✅ 優點 3：可維護性（Maintainability）

修改某一層不影響其他層：

**場景 1**：更換資料庫從 MySQL 到 PostgreSQL
- ✅ 只需修改 Repository 層的查詢語法
- ✅ Service 和 Controller 完全不用改

**場景 2**：API 格式改變（從 REST 改為 GraphQL）
- ✅ 只需修改 Controller 層
- ✅ Service 和 Repository 完全不用改

**場景 3**：業務規則改變（例如：筆記標題最少要 5 個字）
- ✅ 只需修改 Service 層的驗證邏輯
- ✅ Controller 和 Repository 完全不用改

#### ✅ 優點 4：可重用性（Reusability）

Service 層可以被多個 Controller 使用：

```java
// REST API Controller
@RestController
public class RestNoteController {
    @Autowired NoteService noteService;  // 重用同一個 Service

    @PostMapping("/api/notes")
    public Note createNote(@RequestBody NoteDTO dto) {
        return noteService.createNote(dto);
    }
}

// GraphQL Controller
@Controller
public class GraphQLNoteController {
    @Autowired NoteService noteService;  // 重用同一個 Service

    @MutationMapping
    public Note createNote(@Argument NoteInput input) {
        return noteService.createNote(input);
    }
}

// 排程任務
@Component
public class NoteScheduledTask {
    @Autowired NoteService noteService;  // 重用同一個 Service

    @Scheduled(cron = "0 0 1 * * ?")
    public void createDailyNote() {
        noteService.createNote(generateDailyNoteDTO());
    }
}
```

### 層與層之間的溝通規則

#### 規則 1：單向依賴

```
Controller ──依賴──> Service ──依賴──> Repository
                                           ↓
                                       Database
```

- ✅ Controller 可以呼叫 Service
- ✅ Service 可以呼叫 Repository
- ❌ Repository 不應該呼叫 Service
- ❌ Service 不應該呼叫 Controller

#### 規則 2：不跳層呼叫

```java
// ❌ 不好：Controller 跳過 Service 直接呼叫 Repository
@RestController
public class BadController {
    @Autowired NoteRepository noteRepository;  // 不應該直接依賴 Repository

    @GetMapping("/notes/{id}")
    public Note getNote(@PathVariable Integer id) {
        return noteRepository.findById(id).orElse(null);
    }
}

// ✅ 好：通過 Service 層
@RestController
public class GoodController {
    @Autowired NoteService noteService;  // 只依賴 Service

    @GetMapping("/notes/{id}")
    public Note getNote(@PathVariable Integer id) {
        return noteService.findById(id);
    }
}
```

#### 規則 3：使用 DTO 在層間傳輸資料

```java
// Controller 層使用 DTO
@PostMapping("/notes")
public NoteResponse createNote(@RequestBody NoteCreationDTO dto) {
    Note note = noteService.createNote(dto);
    return new NoteResponse(note);  // 轉換為 Response DTO
}

// Service 層使用 Entity
public Note createNote(NoteCreationDTO dto) {
    Note note = new Note();
    note.setTitle(dto.getNewTitle());
    return noteRepository.save(note);
}
```

## 1.4 技術棧深度解析

### 核心框架

#### Spring Boot 3.4.11
- **作用**：快速開發企業級應用的框架
- **特色**：
  - 自動配置（Auto-configuration）
  - 內嵌伺服器（Tomcat）
  - 生產就緒功能（健康檢查、指標監控）
  - 依賴管理簡化

#### Java 24
- **為什麼用最新版本？**
  - 模式匹配增強（Pattern Matching）
  - Record 類別
  - Switch 表達式
  - 文字區塊（Text Blocks）

**專案中的實際應用**：
```java
// 使用 Record（Java 14+）
public record Authorization(User user, ModelFactoryService modelFactoryService) {
    // 自動產生建構子、getter、equals、hashCode
}

// 使用模式匹配（Java 21+）
public <T> void assertAuthorization(T object) {
    switch (object) {
        case Note note -> assertAuthorizationNote(note);
        case Notebook notebook -> assertAuthorizationNotebook(notebook);
        case Circle circle -> assertAuthorizationCircle(circle);
        default -> throw new IllegalArgumentException();
    }
}
```

### 資料庫與持久化

#### MySQL 9.4.0
- **特色**：
  - 支援 VECTOR 類型（用於 AI 嵌入向量）
  - JSON 資料類型
  - 全文檢索
  - 交易支援（ACID）

#### Flyway
- **作用**：資料庫版本控制工具
- **為什麼需要？**
  - 追蹤 Schema 變更歷史
  - 團隊協作時保持資料庫一致
  - 自動化部署資料庫變更

#### Redis
- **用途**：
  - Session 儲存
  - 快取
  - 提升效能

### 建構與依賴管理

#### Gradle
```gradle
// build.gradle 關鍵配置
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.4.11'
    id 'io.spring.dependency-management' version '1.1.7'
}

java {
    sourceCompatibility = '24'
    targetCompatibility = '24'
}

dependencies {
    // Spring Boot Starters
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-security'

    // 資料庫
    runtimeOnly 'com.mysql:mysql-connector-j:9.4.0'
    implementation 'org.flywaydb:flyway-mysql'

    // 工具
    compileOnly 'org.projectlombok:lombok:1.18.42'

    // 測試
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}
```

## 1.5 專案特色與亮點

### 🌟 特色 1：多環境配置管理

專案使用 Spring Profiles 管理不同環境的配置：

```yaml
# application.yml
---
# 測試環境
spring:
  config.activate.on-profile: test
  datasource:
    url: jdbc:mysql://localhost:3309/doughnut_test

---
# 生產環境
spring:
  config.activate.on-profile: prod
  datasource:
    url: jdbc:mysql://db-server:3306/doughnut
  security:
    oauth2.client.registration.github:
      clientId: ${OAUTH2_github_client_id}
```

### 🌟 特色 2：AI 整合

整合 OpenAI API 提供智慧功能：
- 自動生成學習題目
- AI 對話助手
- 筆記內容建議
- 語音轉文字

### 🌟 特色 3：完整的測試覆蓋

- 131 個測試檔案
- 測試資料建構器模式（Test Data Builder）
- 整合測試和單元測試兼備
- Mock 外部服務

### 🌟 特色 4：資料庫遷移管理

118 個 Flyway 遷移檔案，展現專案演進歷史：
```
V10000063__baseline.sql           # 基準版本
V200000101__create_circles.sql    # 新增圈子功能
V200000196__create_note_embeddings.sql  # 新增 AI 嵌入
```

### 🌟 特色 5：OAuth2 認證

生產環境使用 GitHub OAuth2 認證：
```java
@Configuration
@Profile("prod")
@EnableWebSecurity
public class ProductionConfiguration {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) {
        http.oauth2Login(Customizer.withDefaults());
        return http.build();
    }
}
```

## 1.6 學習路線建議

### 初學者路線（建議 4-6 週）

**第 1 週：理解專案結構**
- [ ] 閱讀本章內容
- [ ] 在 IDE 中打開專案，瀏覽目錄結構
- [ ] 找到並理解 `DoughnutApplication.java`
- [ ] 嘗試執行專案

**第 2 週：學習 Spring Boot 基礎**
- [ ] 閱讀第二部分：Spring Boot 框架應用
- [ ] 理解依賴注入
- [ ] 學習常用註解
- [ ] 實作一個簡單的 Controller

**第 3 週：資料持久化**
- [ ] 閱讀第三部分：資料持久化層設計
- [ ] 理解 JPA 和 Hibernate
- [ ] 學習實體關係映射
- [ ] 實作一個簡單的 Repository

**第 4 週：REST API**
- [ ] 閱讀第四部分：REST API 設計
- [ ] 理解 RESTful 設計原則
- [ ] 學習 DTO 模式
- [ ] 實作 CRUD API

**第 5 週：測試**
- [ ] 閱讀第五部分：測試策略與實踐
- [ ] 學習寫單元測試
- [ ] 學習寫整合測試
- [ ] 為自己的程式碼寫測試

**第 6 週：進階主題**
- [ ] 閱讀第六部分：設計模式
- [ ] 閱讀第七部分：安全機制
- [ ] 閱讀第八部分：異常處理
- [ ] 回顧整個專案，串聯所有知識

### 進階開發者路線（建議 2-3 週）

**重點學習**：
1. 設計模式的實際應用
2. 測試資料建構器的設計
3. AI 服務整合架構
4. 安全機制設計
5. 異常處理策略

## 下一步

現在你已經對專案有了整體的認識，接下來讓我們深入學習：

👉 [第二部分：Spring Boot 框架應用](02-spring-boot.md)

在那裡，你將學習：
- 依賴注入的原理和實踐
- Spring 註解的詳細用法
- 如何配置和管理 Spring Boot 應用

---

**提示**：學習過程中，建議你：
1. 邊看文件邊看程式碼
2. 使用 IDE 的「跳轉到定義」功能追蹤程式碼
3. 嘗試修改程式碼並觀察結果
4. 執行測試並理解測試邏輯
