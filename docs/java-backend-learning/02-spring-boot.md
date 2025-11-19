# 第二部分：Spring Boot 框架應用 🍃

## 2.1 Spring Boot 核心概念

### 什麼是 Spring Boot？

Spring Boot 是 Spring 框架的簡化版本，提供「開箱即用」的開發體驗。

**核心特性**：
- **自動配置（Auto-configuration）**：根據你添加的依賴自動配置應用
- **起步依賴（Starter Dependencies）**：簡化依賴管理
- **內嵌伺服器（Embedded Server）**：無需部署 WAR 檔案
- **生產就緒（Production-ready）**：內建健康檢查、指標監控等功能

**本專案版本**：Spring Boot 3.4.11 + Java 24

### 應用程式入口點

```java
// 檔案：DoughnutApplication.java:25
@SpringBootApplication  // ⭐ 核心註解
public class DoughnutApplication {
  public static void main(String[] args) {
    SpringApplication.run(DoughnutApplication.class, args);
  }
}
```

**`@SpringBootApplication` 包含三個註解**：
1. `@Configuration` - 標記為配置類別
2. `@EnableAutoConfiguration` - 啟用自動配置
3. `@ComponentScan` - 掃描元件

## 2.2 依賴注入（Dependency Injection）⭐⭐⭐

### 什麼是依賴注入？

**傳統方式**：自己建立所需的物件
```java
// ❌ 緊耦合
public class NoteController {
    private NoteService noteService = new NoteService(); // 自己 new
}
```

**依賴注入方式**：Spring 幫你建立並注入
```java
// ✅ 鬆耦合
@RestController
public class NoteController {
    private final NoteService noteService;

    // Spring 自動注入
    public NoteController(NoteService noteService) {
        this.noteService = noteService;
    }
}
```

### 三種注入方式

#### 1️⃣ 建構子注入（Constructor Injection）⭐ 推薦

```java
// 檔案：controllers/NoteController.java:57
@RestController
@SessionScope
public class NoteController {
    private final NoteService noteService;  // final 保證不可變
    private final UserModel currentUser;

    // ⭐ 建構子注入
    public NoteController(NoteService noteService, UserModel currentUser) {
        this.noteService = noteService;
        this.currentUser = currentUser;
    }
}
```

**優點**：
- ✅ 不可變性（使用 `final`）
- ✅ 可測試性（測試時可傳入 mock 物件）
- ✅ 強制依賴（缺少依賴時編譯錯誤）
- ✅ Spring 官方推薦

#### 2️⃣ 欄位注入（Field Injection）

```java
// 檔案：factoryServices/ModelFactoryService.java:18
@Service
public class ModelFactoryService {
    @Autowired public NoteRepository noteRepository;  // 欄位注入
    @Autowired public UserRepository userRepository;
}
```

**缺點**：
- ❌ 無法使用 `final`
- ❌ 難以進行單元測試
- ❌ 隱藏依賴關係

**何時使用**：只在工廠服務等特殊情況下使用

#### 3️⃣ Setter 注入（不推薦）

```java
// 不推薦，專案中未使用
@Service
public class SomeService {
    private NoteService noteService;

    @Autowired
    public void setNoteService(NoteService noteService) {
        this.noteService = noteService;
    }
}
```

### 為什麼依賴注入很重要？

**範例場景**：測試 NoteController

```java
// 使用建構子注入，測試很簡單
@Test
void testController() {
    // 建立 mock 物件
    NoteService mockService = mock(NoteService.class);
    UserModel mockUser = mock(UserModel.class);

    // 手動注入
    NoteController controller = new NoteController(mockService, mockUser);

    // 測試
    controller.createNote(dto);
    verify(mockService).createNote(any());
}
```

### 深入理解：IoC 容器的工作原理

#### 什麼是 IoC（控制反轉）？

**傳統的控制流程**：
```java
// 你的程式碼控制一切
public class TraditionalApp {
    public static void main(String[] args) {
        // 你決定何時建立物件
        Database db = new MySQLDatabase();
        UserRepository repo = new UserRepository(db);
        UserService service = new UserService(repo);
        UserController controller = new UserController(service);

        // 你決定何時呼叫方法
        controller.getUser(123);
    }
}
```

**IoC（控制反轉）**：
```java
// Spring 容器控制物件的建立和生命週期
@SpringBootApplication
public class SpringApp {
    public static void main(String[] args) {
        // Spring 容器接管控制權
        SpringApplication.run(SpringApp.class, args);
        // Spring 自動：
        // 1. 掃描所有標註的類別
        // 2. 建立物件實例
        // 3. 注入依賴
        // 4. 管理生命週期
    }
}
```

**為什麼叫「反轉」？**
- **傳統方式**：你的程式碼呼叫框架 → 你控制
- **IoC 方式**：框架呼叫你的程式碼 → 框架控制（控制權反轉）

#### Spring IoC 容器的運作過程

讓我們深入了解 Spring 容器啟動時發生的事情：

```
1. 應用程式啟動
   ↓
2. 掃描階段（Component Scanning）
   - 掃描 @Component, @Service, @Repository, @Controller
   - 建立 BeanDefinition（Bean 的定義資訊）
   ↓
3. Bean 實例化（Instantiation）
   - 根據 BeanDefinition 建立實際物件
   - 解決依賴關係（誰需要誰）
   ↓
4. 依賴注入（Dependency Injection）
   - 將依賴注入到需要的 Bean 中
   - 處理循環依賴
   ↓
5. 初始化（Initialization）
   - 呼叫 @PostConstruct 方法
   - 執行初始化回呼
   ↓
6. Bean 就緒，可以使用
   ↓
7. 應用程式關閉時
   - 呼叫 @PreDestroy 方法
   - 清理資源
```

#### 實際範例：Spring 如何建立和注入 Bean

**步驟 1：掃描和註冊**

```java
// Spring 掃描到這個類別
@Service  // ← Spring: "發現一個需要管理的 Bean"
public class NoteService {
    private final NoteRepository noteRepository;

    public NoteService(NoteRepository noteRepository) {
        this.noteRepository = noteRepository;
    }
}

// Spring 內部的動作（簡化版）：
// beanFactory.registerBeanDefinition("noteService",
//     new BeanDefinition(NoteService.class,
//                       dependencies: [NoteRepository.class]));
```

**步驟 2：解析依賴關係**

```java
// Spring 分析：
// noteService 需要 noteRepository
// noteRepository 需要 EntityManager
// EntityManager 由 Spring Data JPA 自動配置提供

// 建立順序：
// EntityManager → NoteRepository → NoteService
```

**步驟 3：實例化和注入**

```java
// Spring 的內部邏輯（簡化版）：

// 1. 建立 EntityManager（由 Spring Boot 自動配置）
EntityManager em = createEntityManager();

// 2. 建立 NoteRepository（Spring Data JPA 代理）
NoteRepository repo = createRepositoryProxy(NoteRepository.class, em);

// 3. 建立 NoteService
NoteService service = new NoteService(repo);  // 注入依賴

// 4. 存入容器
beanFactory.put("noteService", service);
```

#### Bean 的作用域如何運作

```java
// Singleton（預設）- 整個應用程式共用一個實例
@Service  // 預設是 singleton
public class NoteService {
    // Spring 容器中只有一個 NoteService 實例
    // 所有人拿到的都是同一個
}

// Request Scope - 每個 HTTP 請求一個實例
@Component
@RequestScope
public class CurrentUserFetcher {
    // 每個 HTTP 請求都會建立新實例
    // 請求結束後銷毀
}

// Session Scope - 每個使用者會話一個實例
@RestController
@SessionScope
public class NoteController {
    private final UserModel currentUser;

    // 同一個使用者的所有請求共用這個 Controller 實例
    // currentUser 在整個會話期間保持不變
}
```

**作用域運作原理**：

```java
// Spring 內部使用 Proxy（代理）實現作用域

// 對於 @RequestScope 的 Bean：
public class RequestScopedBeanProxy {
    public Object getBean() {
        // 從當前 HTTP 請求中取得或建立 Bean
        HttpServletRequest request = getCurrentRequest();
        Object bean = request.getAttribute("beanName");
        if (bean == null) {
            bean = createNewBean();
            request.setAttribute("beanName", bean);
        }
        return bean;
    }
}
```

#### 循環依賴問題與解決

**什麼是循環依賴？**

```java
// A 需要 B
@Service
public class ServiceA {
    private final ServiceB serviceB;

    public ServiceA(ServiceB serviceB) {
        this.serviceB = serviceB;
    }
}

// B 需要 A - 形成循環！
@Service
public class ServiceB {
    private final ServiceA serviceA;

    public ServiceB(ServiceA serviceA) {  // 無法解決！
        this.serviceA = serviceA;
    }
}
```

**Spring 的解決方法**（僅適用於 setter 注入）：

```java
// 使用 setter 注入可以打破循環
@Service
public class ServiceA {
    private ServiceB serviceB;

    @Autowired  // setter 注入
    public void setServiceB(ServiceB serviceB) {
        this.serviceB = serviceB;
    }
}

// Spring 的處理流程：
// 1. 建立 ServiceA 半成品（未注入依賴）
// 2. 建立 ServiceB 半成品
// 3. 將 ServiceA 注入到 ServiceB
// 4. 將 ServiceB 注入到 ServiceA
// 5. 兩個 Bean 都完成
```

**最佳實踐**：避免循環依賴
- 重新設計類別職責
- 使用事件機制解耦
- 引入中介層

#### 實用技巧：查看 Spring 容器中的所有 Bean

```java
@SpringBootApplication
public class DoughnutApplication {
    public static void main(String[] args) {
        ConfigurableApplicationContext context =
            SpringApplication.run(DoughnutApplication.class, args);

        // 列出所有 Bean
        String[] beanNames = context.getBeanDefinitionNames();
        System.out.println("Spring 容器中的 Bean 總數：" + beanNames.length);

        // 印出 Bean 名稱
        for (String beanName : beanNames) {
            System.out.println(beanName);
        }

        // 取得特定 Bean
        NoteService noteService = context.getBean(NoteService.class);
    }
}
```

#### 常見疑問解答

**Q: Spring 怎麼知道要掃描哪些套件？**

A: 預設從 `@SpringBootApplication` 所在的套件開始掃描所有子套件。

```java
package com.odde.doughnut;  // 基礎套件

@SpringBootApplication  // 會掃描 com.odde.doughnut 下的所有子套件
public class DoughnutApplication {
}
```

**Q: 如果有兩個相同類型的 Bean 怎麼辦？**

A: 使用 `@Qualifier` 或 `@Primary` 指定。

```java
@Service
@Primary  // 預設使用這個
public class DefaultEmailService implements EmailService {
}

@Service
@Qualifier("gmail")  // 需要時明確指定
public class GmailService implements EmailService {
}

// 使用
public class UserService {
    private final EmailService emailService;

    public UserService(@Qualifier("gmail") EmailService emailService) {
        this.emailService = emailService;  // 注入 GmailService
    }
}
```

**Q: Bean 的建立時機是什麼時候？**

A:
- **Singleton Bean**：應用程式啟動時建立（預設）
- **Lazy Bean**：第一次使用時才建立
- **Prototype Bean**：每次注入時都建立新的

```java
@Service
@Lazy  // 延遲初始化，需要時才建立
public class HeavyService {
    // 啟動時不會建立，第一次使用才建立
}
```

## 2.3 Spring 註解詳解

### 元件註解（Component Annotations）

#### @RestController - REST 控制器

```java
@RestController  // = @Controller + @ResponseBody
@RequestMapping("/api/notes")
public class NoteController {
    @GetMapping("/{id}")  // GET /api/notes/123
    public Note getNote(@PathVariable Integer id) {
        return noteService.findById(id);
    }
}
```

**作用**：
- 標記為 Spring 管理的 Bean
- 自動將回傳值序列化為 JSON
- 處理 HTTP 請求

#### @Service - 服務層

```java
// 檔案：services/NoteService.java:12
@Service
public class NoteService {
    private final NoteRepository noteRepository;

    public NoteService(NoteRepository noteRepository) {
        this.noteRepository = noteRepository;
    }

    public Note createNote(NoteCreationDTO dto) {
        // 業務邏輯
    }
}
```

**作用**：
- 標記為業務邏輯層元件
- Spring 自動建立實例
- 語義化標註

#### @Repository - 資料存取層

```java
@Repository  // 雖然 Spring Data JPA 可以省略
public interface NoteRepository extends CrudRepository<Note, Integer> {
    Note findByTitle(String title);
}
```

**作用**：
- 標記為資料存取層元件
- 自動進行資料庫異常轉換

#### @Configuration - 配置類別

```java
// 檔案：configs/SwaggerConfig.java:14
@Configuration
public class SwaggerConfig {
    @Bean  // 定義 Bean
    public OpenApiCustomizer customizer() {
        return openApi -> {
            // 配置邏輯
        };
    }
}
```

### HTTP 映射註解

```java
@GetMapping("/{id}")          // GET 請求
@PostMapping("/create")       // POST 請求
@PutMapping("/{id}")          // PUT 請求（完全更新）
@PatchMapping("/{id}/title")  // PATCH 請求（部分更新）
@DeleteMapping("/{id}")       // DELETE 請求
```

**實際範例**：
```java
// 檔案：controllers/NoteController.java
@RestController
@RequestMapping("/api/notes")
public class NoteController {

    // GET /api/notes/123
    @GetMapping("/{note}")
    public NoteRealm showNote(@PathVariable("note") Note note) {
        return note.toNoteRealm(currentUser.getEntity());
    }

    // POST /api/notes/create
    @PostMapping("/create")
    @Transactional
    public RedirectToNoteResponse createNote(
            @Valid @RequestBody NoteCreationDTO noteCreation) {
        Note note = noteService.createNote(noteCreation);
        return new RedirectToNoteResponse(note.getId());
    }

    // PATCH /api/notes/123/title
    @PatchMapping("/{note}/title")
    public NoteRealm updateTitle(
            @PathVariable("note") Note note,
            @Valid @RequestBody NoteUpdateTitleDTO dto) {
        note.setTitle(dto.getNewTitle());
        noteService.save(note);
        return note.toNoteRealm(currentUser.getEntity());
    }
}
```

### 參數註解

#### @PathVariable - 路徑變數

```java
@GetMapping("/notes/{id}")
public Note getNote(@PathVariable Integer id) {
    // URL: /notes/123
    // id = 123
}

// 指定變數名
@GetMapping("/notes/{noteId}/comments/{commentId}")
public Comment getComment(
        @PathVariable("noteId") Integer noteId,
        @PathVariable("commentId") Integer commentId) {
    // ...
}
```

#### @RequestParam - 查詢參數

```java
@GetMapping("/search")
public List<Note> search(@RequestParam String keyword) {
    // URL: /search?keyword=java
    // keyword = "java"
}

// 可選參數
@GetMapping("/search")
public List<Note> search(
        @RequestParam String keyword,
        @RequestParam(required = false, defaultValue = "10") Integer limit) {
    // URL: /search?keyword=java
    // limit = 10 (預設值)
}
```

#### @RequestBody - 請求體

```java
@PostMapping("/notes")
public Note createNote(@RequestBody NoteCreationDTO dto) {
    // HTTP Body: {"newTitle": "My Note", "wikidataId": "Q123"}
    // 自動轉換為 NoteCreationDTO 物件
}
```

#### @Valid - 驗證

```java
@PostMapping("/notes")
public Note createNote(@Valid @RequestBody NoteCreationDTO dto) {
    // 自動驗證 dto 的欄位
    // 如果驗證失敗，拋出 MethodArgumentNotValidException
}
```

### 作用域註解

#### @SessionScope - 會話作用域

```java
// 檔案：controllers/NoteController.java:57
@RestController
@SessionScope  // 每個使用者會話一個實例
public class NoteController {
    private final UserModel currentUser;

    // currentUser 在整個會話期間保持不變
}
```

#### @RequestScope - 請求作用域

```java
// 檔案：controllers/currentUser/CurrentUserFetcherFromRequest.java
@Component
@RequestScope  // 每個 HTTP 請求一個實例
public class CurrentUserFetcherFromRequest {
    @Bean("currentUser")
    @RequestScope
    public UserModel getCurrentUser() {
        // 每個請求都會呼叫這個方法
    }
}
```

#### @ApplicationScope - 應用作用域（單例）

```java
@Component
@ApplicationScope  // 整個應用共用一個實例（預設）
public class TestabilitySettings {
    // 應用程式級別的共用設定
}
```

## 2.4 配置管理

### application.yml 配置檔案

```yaml
# 檔案：src/main/resources/application.yml
spring:
  profiles:
    active: test  # 預設環境

  datasource:
    url: ${db.url}
    username: ${db.user}
    password: ${db.password}
    driver-class-name: com.mysql.cj.jdbc.Driver

  jpa:
    show-sql: false
    hibernate:
      ddl-auto: none  # 不自動產生 schema

  flyway:
    enabled: true
    clean-on-validation-error: true

  redis:
    host: 127.0.0.1
    port: 6380
    timeout: 2000ms

server:
  port: 8081

# 自訂屬性
spring:
  openai:
    token: ${OPENAI_API_TOKEN}
```

### 多環境配置（Profile）

#### 測試環境

```yaml
---
spring:
  config:
    activate:
      on-profile: test
  datasource:
    url: jdbc:mysql://localhost:3309/doughnut_test
  flyway:
    placeholders:
      embedding_column: "embedding_raw VARBINARY(6144) NOT NULL"
```

#### 生產環境

```yaml
---
spring:
  config:
    activate:
      on-profile: prod
  datasource:
    url: jdbc:mysql://db-server:3306/doughnut
  flyway:
    placeholders:
      embedding_column: "embedding VECTOR(1536) USING VARBINARY NOT NULL"
  security:
    oauth2:
      client:
        registration:
          github:
            clientId: ${OAUTH2_github_client_id}
            clientSecret: ${OAUTH2_github_client_secret}
```

### Profile 特定的配置類別

```java
// 只在生產環境啟用
@Configuration
@Profile("prod")
public class ProductionConfiguration {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) {
        // 生產環境的安全配置
        http.oauth2Login(Customizer.withDefaults());
        return http.build();
    }
}

// 只在測試/E2E 環境啟用
@Configuration
@Profile({"test", "e2e"})
public class NonProductConfiguration {
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

### 讀取配置值

```java
@Service
public class OpenAiService {
    private final String apiToken;

    // 從配置檔案讀取
    public OpenAiService(@Value("${spring.openai.token}") String apiToken) {
        this.apiToken = apiToken;
    }
}
```

## 2.5 Spring Boot Starters

### 什麼是 Starter？

Starter 是一組方便的依賴描述符，簡化依賴管理。

**範例**：`spring-boot-starter-web` 包含：
- Spring MVC
- Jackson（JSON 處理）
- Tomcat（內嵌伺服器）
- Logging
- Validation

### 專案使用的 Starters

```gradle
// 檔案：build.gradle
dependencies {
    // Web 應用
    implementation 'org.springframework.boot:spring-boot-starter-web'

    // 資料庫存取
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'

    // 安全認證
    implementation 'org.springframework.boot:spring-boot-starter-security'
    implementation 'org.springframework.boot:spring-boot-starter-oauth2-client'

    // 驗證
    implementation 'org.springframework.boot:spring-boot-starter-validation'

    // Redis
    implementation 'org.springframework.boot:spring-boot-starter-data-redis'

    // WebSocket
    implementation 'org.springframework.boot:spring-boot-starter-websocket'

    // 測試
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}
```

### Starter 自動配置示例

#### spring-boot-starter-data-jpa

自動配置：
- DataSource（資料源）
- EntityManagerFactory
- TransactionManager
- JPA Repositories

使用方法：
```java
// 1. 定義實體
@Entity
public class Note {
    @Id
    @GeneratedValue
    private Integer id;
}

// 2. 定義 Repository - 自動實作！
public interface NoteRepository extends JpaRepository<Note, Integer> {
}

// 3. 直接使用
@Service
public class NoteService {
    @Autowired
    NoteRepository noteRepository;

    public Note save(Note note) {
        return noteRepository.save(note);  // 已自動實作
    }
}
```

#### spring-boot-starter-web

自動配置：
- DispatcherServlet
- HttpMessageConverters（JSON 轉換）
- 內嵌 Tomcat
- Error 頁面

使用方法：
```java
@RestController
public class HelloController {
    @GetMapping("/hello")
    public String hello() {
        return "Hello, Spring Boot!";  // 自動轉為 JSON
    }
}
```

## 2.6 Bean 的生命週期與作用域

### Bean 建立流程

```
1. 實例化（Instantiation）
   ↓
2. 填入屬性（Populate Properties）
   ↓
3. 呼叫 Aware 介面方法
   ↓
4. 呼叫 BeanPostProcessor 的 postProcessBeforeInitialization
   ↓
5. 呼叫初始化方法（@PostConstruct）
   ↓
6. 呼叫 BeanPostProcessor 的 postProcessAfterInitialization
   ↓
7. Bean 就緒
   ↓
8. 容器關閉時呼叫銷毀方法（@PreDestroy）
```

### 初始化和銷毀

```java
@Service
public class SomeService {

    @PostConstruct  // 初始化方法
    public void init() {
        System.out.println("Service initialized");
    }

    @PreDestroy  // 銷毀方法
    public void destroy() {
        System.out.println("Service destroyed");
    }
}
```

### Bean 作用域

| 作用域 | 說明 | 使用場景 |
|--------|------|----------|
| singleton | 單例（預設） | 無狀態的 Service |
| prototype | 每次請求建立新實例 | 有狀態的物件 |
| request | 每個 HTTP 請求一個實例 | 請求相關的資料 |
| session | 每個會話一個實例 | 使用者會話資料 |
| application | 整個 ServletContext 一個實例 | 應用級共用資料 |

**範例**：
```java
@Service
@Scope("prototype")  // 每次注入都建立新實例
public class PrototypeService {
}

@RestController
@SessionScope  // 每個使用者會話一個實例
public class UserController {
}
```

## 2.7 事件驅動編程

### Flyway 遷移事件範例

```java
// 檔案：configs/FlyWayFreeVersionRealMigration.java
@Configuration
@Profile({"!test"})
public class FlyWayFreeVersionRealMigration {
    @Autowired Flyway flyway;

    // 應用程式啟動完成後執行
    @EventListener(ApplicationReadyEvent.class)
    public void actualMigration() {
        flyway.repair();
        flyway.migrate();
    }
}
```

### Spring 內建事件

- `ContextRefreshedEvent` - 容器初始化或重新整理
- `ContextStartedEvent` - 容器啟動
- `ContextStoppedEvent` - 容器停止
- `ContextClosedEvent` - 容器關閉
- `ApplicationReadyEvent` - 應用程式就緒

## 2.8 定時任務（Scheduled Tasks）

### 啟用定時任務

```java
// 檔案：configs/SchedulingConfig.java
@Configuration
@EnableScheduling  // 啟用定時任務
@Profile("prod")   // 只在生產環境執行
public class SchedulingConfig {
}
```

### 定時任務範例

```java
// 檔案：services/EmbeddingMaintenanceJob.java
@Service
@Profile("prod")
public class EmbeddingMaintenanceJob {

    // 每 5 分鐘執行一次
    @Scheduled(cron = "0 */5 * * * *")
    public void updateAllNotebooks() {
        // 定時維護邏輯
    }
}
```

**Cron 表達式說明**：
```
┌───────────── 秒（0-59）
│ ┌─────────── 分（0-59）
│ │ ┌───────── 時（0-23）
│ │ │ ┌─────── 日（1-31）
│ │ │ │ ┌───── 月（1-12）
│ │ │ │ │ ┌─── 星期（0-7，0 和 7 都表示星期日）
│ │ │ │ │ │
0 */5 * * * *  每 5 分鐘
0 0 1 * * ?    每天凌晨 1 點
0 0 * * * *    每小時
```

## 2.9 實際應用範例：完整的請求流程

讓我們追蹤一個完整的 HTTP 請求：

### 請求：`POST /api/notes/create`

```json
{
  "newTitle": "學習 Spring Boot",
  "wikidataId": "Q2334"
}
```

### 1. Spring Boot 接收請求

```
HTTP Request
    ↓
DispatcherServlet（Spring MVC 核心）
    ↓
找到對應的 @RestController
```

### 2. Controller 處理

```java
@RestController
@SessionScope
@RequestMapping("/api/notes")
class NoteController {
    private final NoteService noteService;
    private final UserModel currentUser;  // Session scope, 自動注入

    @PostMapping("/create")
    @Transactional
    public RedirectToNoteResponse createNote(
            @Valid @RequestBody NoteCreationDTO noteCreation) {

        // 1. Spring 自動驗證 @Valid
        // 2. 呼叫 Service
        Note note = noteService.createNote(noteCreation, currentUser);

        // 3. 回傳回應
        return new RedirectToNoteResponse(note.getId());
    }
}
```

### 3. Service 處理業務邏輯

```java
@Service
public class NoteService {
    private final NoteRepository noteRepository;

    public Note createNote(NoteCreationDTO dto, UserModel user) {
        // 業務邏輯
        Note note = new Note();
        note.setTitle(dto.getNewTitle());
        note.setCreator(user.getEntity());

        // 儲存
        return noteRepository.save(note);
    }
}
```

### 4. Repository 與資料庫互動

```java
public interface NoteRepository extends CrudRepository<Note, Integer> {
    // Spring Data JPA 自動實作 save() 方法
}
```

### 5. 回傳 JSON 回應

```
Service 回傳 Note 物件
    ↓
Controller 回傳 RedirectToNoteResponse
    ↓
Jackson 自動將物件轉為 JSON
    ↓
HTTP Response: {"id": 123}
```

## 2.10 最佳實踐總結

### ✅ 使用建構子注入

```java
// ✅ 推薦
@Service
public class NoteService {
    private final NoteRepository repository;

    public NoteService(NoteRepository repository) {
        this.repository = repository;
    }
}

// ❌ 避免
@Service
public class NoteService {
    @Autowired
    private NoteRepository repository;
}
```

### ✅ 使用 Profile 管理環境

```java
@Configuration
@Profile("prod")
public class ProductionConfig {
    // 生產環境專用配置
}
```

### ✅ 善用 Starter

```gradle
// 使用 starter 而非單獨的依賴
implementation 'org.springframework.boot:spring-boot-starter-web'
```

### ✅ 外部化配置

```yaml
# 使用環境變數
spring:
  openai:
    token: ${OPENAI_API_TOKEN}
```

## 下一步

現在你已經掌握了 Spring Boot 的核心概念，接下來讓我們學習資料持久化：

👉 [第三部分：資料持久化層設計](03-data-persistence.md)

你將學習：
- JPA 和 Hibernate 如何運作
- 實體關係映射
- Repository 模式的深度應用
- Flyway 資料庫遷移

---

**練習建議**：
1. 建立一個簡單的 Spring Boot 專案
2. 實作一個 Controller 和 Service
3. 嘗試不同的注入方式
4. 使用不同的 Profile 配置
