# 第六部分：設計模式應用 🎨

## 什麼是設計模式？

設計模式是**解決常見問題的可重用解決方案**。

就像建築藍圖一樣：
- 不是具體的程式碼
- 而是解決問題的思路和框架
- 經過實踐驗證的最佳實踐

### 為什麼要學設計模式？

```
問題：每次建立物件都要寫重複的初始化邏輯
解決方案：工廠模式

問題：物件建立過程複雜，參數很多
解決方案：建造者模式

問題：需要在執行時動態選擇演算法
解決方案：策略模式

問題：不同資料來源有不同的存取方式
解決方案：倉儲模式
```

## 6.1 工廠模式（Factory Pattern）

### 什麼問題？

**場景**：建立物件時需要複雜的初始化邏輯

```java
// ❌ 不好的做法：到處都是建立邏輯
public class NoteController {
    public void createNote() {
        User user = getUser();
        Note note = new Note();
        note.setCreator(user);
        note.setCreatedAt(new Timestamp(System.currentTimeMillis()));
        note.setNotebook(user.getDefaultNotebook());
        // ... 更多初始化邏輯
    }
}

public class NoteService {
    public void anotherMethod() {
        User user = getUser();
        Note note = new Note();
        note.setCreator(user);
        note.setCreatedAt(new Timestamp(System.currentTimeMillis()));
        note.setNotebook(user.getDefaultNotebook());
        // ... 重複的邏輯！
    }
}
```

### 解決方案：工廠模式

**核心思想**：將物件的建立邏輯集中到一個地方

```
客戶端              工廠              產品
────────     ─→    ──────────    ─→   ──────
Controller          Factory           Note
Service             建立邏輯          User
                    都在這裡          Notebook
```

### 專案中的實作：ModelFactoryService

```java
// 檔案：factoryServices/ModelFactoryService.java
@Service
public class ModelFactoryService {
    @Autowired public NoteRepository noteRepository;
    @Autowired public UserRepository userRepository;
    @Autowired public NotebookRepository notebookRepository;
    @Autowired public LinkRepository linkRepository;

    /**
     * 工廠方法：建立 UserModel
     * 為什麼需要？UserModel 需要注入 ModelFactoryService
     */
    public UserModel toUserModel(User user) {
        return new UserModel(user, this);
    }

    /**
     * 工廠方法：建立 Note 連結
     * 為什麼需要？建立連結的邏輯複雜，需要設定多個屬性
     */
    public Note createLink(Note source, Note target, User creator, LinkType type) {
        // 複雜的建立邏輯
        Note link = buildALink(source, target, creator, type);

        // 驗證
        validateLink(link);

        // 儲存
        noteRepository.save(link);

        return link;
    }

    private Note buildALink(Note source, Note target, User creator, LinkType type) {
        Note link = new Note();
        link.setCreator(creator);
        link.setParent(source);
        link.setLinkType(type);
        link.setTargetNote(target);
        link.setCreatedAt(new Timestamp(System.currentTimeMillis()));
        // ... 更多初始化
        return link;
    }

    /**
     * 統一的儲存方法
     */
    public <T> void save(T entity) {
        if (entity instanceof Note) {
            noteRepository.save((Note) entity);
        } else if (entity instanceof User) {
            userRepository.save((User) entity);
        }
        // ... 更多類型
    }
}
```

### 使用工廠的好處

```java
// ✅ 使用工廠後：乾淨簡單
@RestController
public class NoteController {
    @Autowired private ModelFactoryService modelFactory;

    public void createNote() {
        User user = getUser();
        Note source = getNoteById(1);
        Note target = getNoteById(2);

        // 一行程式碼，複雜邏輯都在工廠中
        Note link = modelFactory.createLink(source, target, user, LinkType.RELATED);
    }
}
```

### 工廠模式的優點

| 優點 | 說明 | 範例 |
|------|------|------|
| **集中管理** | 建立邏輯在一個地方 | 修改建立邏輯只需改工廠 |
| **隱藏複雜性** | 客戶端不需要知道細節 | Controller 不知道 Link 的複雜建立過程 |
| **容易測試** | 可以 Mock 工廠 | 測試時可以用假的工廠 |
| **易於擴充** | 新增產品類型很容易 | 新增新的 create 方法 |

### 工廠模式的類型

```java
// 1️⃣ 簡單工廠（Simple Factory）- 專案中使用的
public class ModelFactoryService {
    public UserModel toUserModel(User user) {
        return new UserModel(user, this);
    }
}

// 2️⃣ 工廠方法（Factory Method）
public interface NoteFactory {
    Note createNote();
}

public class StandardNoteFactory implements NoteFactory {
    public Note createNote() {
        return new Note();
    }
}

public class LinkNoteFactory implements NoteFactory {
    public Note createNote() {
        Note link = new Note();
        link.setLinkType(LinkType.RELATED);
        return link;
    }
}

// 3️⃣ 抽象工廠（Abstract Factory）
public interface UIFactory {
    Button createButton();
    TextBox createTextBox();
}

public class WindowsFactory implements UIFactory {
    public Button createButton() { return new WindowsButton(); }
    public TextBox createTextBox() { return new WindowsTextBox(); }
}
```

### 實戰範例：測試資料建構器工廠

專案中的另一個工廠模式應用：

```java
// 檔案：testability/MakeMe.java
@Component
public class MakeMe {
    @Autowired private ModelFactoryService modelFactoryService;

    /**
     * 測試用工廠：快速建立測試資料
     */
    public MakeMe.NoteMaker aNote() {
        return new NoteMaker();
    }

    public MakeMe.UserMaker aUser() {
        return new UserMaker();
    }

    // Builder 模式 + 工廠模式
    public class NoteMaker {
        private String title = "Test Note";
        private User creator;
        private Notebook notebook;

        public NoteMaker withTitle(String title) {
            this.title = title;
            return this;
        }

        public NoteMaker byUser(User user) {
            this.creator = user;
            return this;
        }

        public Note please() {
            Note note = new Note();
            note.setTitle(title);
            note.setCreator(creator != null ? creator : aUser().please());
            note.setNotebook(notebook != null ? notebook : aNotebook().please());
            return modelFactoryService.noteRepository.save(note);
        }
    }
}

// 測試中使用
@Test
void testNoteCreation() {
    Note note = makeMe.aNote()
        .withTitle("My Test Note")
        .byUser(testUser)
        .please();

    assertThat(note.getTitle(), equalTo("My Test Note"));
}
```

## 6.2 建造者模式（Builder Pattern）

### 什麼問題？

**場景**：物件有很多可選參數，建構子會變得很複雜

```java
// ❌ 問題 1：建構子地獄（Constructor Hell）
public class ConversationMessage {
    public ConversationMessage(String message) { ... }
    public ConversationMessage(String message, Boolean read) { ... }
    public ConversationMessage(String message, Boolean read, Timestamp time) { ... }
    public ConversationMessage(String message, Boolean read, Timestamp time, User sender) { ... }
    // 10 個參數 = 1024 個建構子？！
}

// ❌ 問題 2：參數順序難記
ConversationMessage msg = new ConversationMessage(
    "Hello",
    false,
    new Timestamp(...),
    user,
    null,
    true,
    false
);
// 這些 boolean 和 null 分別是什麼意思？
```

### 解決方案：建造者模式

**核心思想**：用鏈式呼叫逐步建立物件

```
new ConversationMessage("Hello", false, ...)
                ↓
ConversationMessage.builder()
    .message("Hello")
    .readByReceiver(false)
    .build()
```

### 使用 Lombok @Builder

Lombok 自動產生 Builder 程式碼：

```java
@Entity
@Builder                    // ⭐ Lombok 自動產生 Builder
@NoArgsConstructor          // JPA 需要無參建構子
@AllArgsConstructor         // Builder 需要全參建構子
public class ConversationMessage {
    private String message;

    @Builder.Default        // ⭐ 預設值
    private Boolean readByReceiver = false;

    private Timestamp sentAt;
    private User sender;
    private User receiver;
}

// 使用 - 清晰易讀
ConversationMessage msg = ConversationMessage.builder()
    .message("Hello")
    .sender(user1)
    .receiver(user2)
    .sentAt(new Timestamp(System.currentTimeMillis()))
    .readByReceiver(false)
    .build();

// 只設定必要的欄位
ConversationMessage simpleMsg = ConversationMessage.builder()
    .message("Hi")
    .build();  // 其他欄位使用預設值
```

### Lombok 產生的程式碼（背後的原理）

```java
// Lombok 自動產生以下程式碼：
public class ConversationMessage {
    // 欄位
    private String message;
    private Boolean readByReceiver = false;

    // Builder 類別
    public static class ConversationMessageBuilder {
        private String message;
        private Boolean readByReceiver;

        // Setter 方法（返回 this）
        public ConversationMessageBuilder message(String message) {
            this.message = message;
            return this;  // ⭐ 返回 this 實現鏈式呼叫
        }

        public ConversationMessageBuilder readByReceiver(Boolean read) {
            this.readByReceiver = read;
            return this;
        }

        // build() 方法
        public ConversationMessage build() {
            ConversationMessage msg = new ConversationMessage();
            msg.message = this.message;
            msg.readByReceiver = this.readByReceiver != null
                ? this.readByReceiver
                : false;  // 預設值
            return msg;
        }
    }

    // 靜態工廠方法
    public static ConversationMessageBuilder builder() {
        return new ConversationMessageBuilder();
    }
}
```

### 自訂 Builder - 更複雜的建立邏輯

當需要更多控制時，可以自訂 Builder：

```java
// 檔案：models/ImageBuilder.java
public class ImageBuilder {

    /**
     * 從上傳的檔案建立 Image
     * 包含檔案處理、驗證等複雜邏輯
     */
    public Image buildImageFromUploadedImage(User user, MultipartFile file)
            throws IOException {

        // 1. 驗證
        validateFile(file);

        // 2. 處理檔案
        AttachmentBlob blob = getImageBlob(file);

        // 3. 建立 Image
        Image image = new Image();
        image.setUser(user);
        image.setName(file.getOriginalFilename());
        image.setBlob(blob);
        image.setUploadedAt(new Timestamp(System.currentTimeMillis()));
        image.setContentType(file.getContentType());
        image.setSize(file.getSize());

        return image;
    }

    private AttachmentBlob getImageBlob(MultipartFile file) throws IOException {
        byte[] bytes = file.getBytes();
        // 可能的處理：壓縮、格式轉換等
        return new AttachmentBlob(bytes);
    }

    private void validateFile(MultipartFile file) {
        if (file.isEmpty()) {
            throw new IllegalArgumentException("File is empty");
        }
        if (file.getSize() > 10 * 1024 * 1024) {  // 10MB
            throw new IllegalArgumentException("File too large");
        }
        String contentType = file.getContentType();
        if (!contentType.startsWith("image/")) {
            throw new IllegalArgumentException("Not an image file");
        }
    }
}

// 使用
@Service
public class ImageService {
    @Autowired private ImageBuilder imageBuilder;

    public Image uploadImage(User user, MultipartFile file) throws IOException {
        // 簡單的一行呼叫，複雜邏輯都在 Builder 中
        return imageBuilder.buildImageFromUploadedImage(user, file);
    }
}
```

### Builder 模式的優點

| 優點 | 說明 | 範例 |
|------|------|------|
| **可讀性高** | 程式碼像是在閱讀英文 | `.message("Hello").sender(user)` |
| **參數可選** | 只設定需要的欄位 | 不需要傳 null 或預設值 |
| **類型安全** | 編譯時檢查 | 不會弄錯參數順序 |
| **不可變物件** | 可以建立 immutable 物件 | 執行緒安全 |

### Builder vs 建構子

```java
// ❌ 建構子：參數多時很混亂
ConversationMessage msg = new ConversationMessage(
    "Hello",                           // message
    user1,                             // sender
    user2,                             // receiver
    new Timestamp(...),                // sentAt
    false,                             // readByReceiver
    true,                              // important
    null                               // attachments
);
// 哪個是 sender？哪個是 receiver？

// ✅ Builder：清晰明確
ConversationMessage msg = ConversationMessage.builder()
    .message("Hello")
    .sender(user1)                     // 清楚知道這是 sender
    .receiver(user2)                   // 清楚知道這是 receiver
    .sentAt(new Timestamp(...))
    .readByReceiver(false)
    .important(true)
    .build();
```

### 進階：Fluent Builder（流暢建造者）

```java
// 自訂更流暢的 API
public class NoteBuilder {
    private Note note = new Note();

    public NoteBuilder titled(String title) {
        note.setTitle(title);
        return this;
    }

    public NoteBuilder createdBy(User user) {
        note.setCreator(user);
        return this;
    }

    public NoteBuilder in(Notebook notebook) {
        note.setNotebook(notebook);
        return this;
    }

    public NoteBuilder withDetails(String details) {
        note.setDetails(details);
        return this;
    }

    public Note build() {
        validate();
        return note;
    }

    private void validate() {
        if (note.getTitle() == null) {
            throw new IllegalStateException("Title is required");
        }
    }
}

// 使用 - 像在閱讀英文句子
Note note = new NoteBuilder()
    .titled("Java 學習筆記")
    .createdBy(currentUser)
    .in(javaNotebook)
    .withDetails("學習 Spring Boot 的筆記")
    .build();
```

## 6.3 策略模式（Strategy Pattern）

### 什麼問題？

**場景**：根據不同情境使用不同的演算法

```java
// ❌ 不好的做法：使用 if-else 或 switch
public class QuizService {
    public List<Note> getQuizNotes(String mode) {
        List<Note> notes = getAllNotes();

        if (mode.equals("test")) {
            // 測試環境：不打亂（可預測）
            return notes;
        } else if (mode.equals("production")) {
            // 生產環境：隨機打亂
            Collections.shuffle(notes);
            return notes;
        } else {
            throw new IllegalArgumentException("Unknown mode");
        }
    }
}

// 問題：
// 1. 新增演算法需要修改現有程式碼
// 2. 違反開放封閉原則
// 3. if-else 容易變得很複雜
```

### 解決方案：策略模式

**核心思想**：定義一系列演算法，讓它們可以互換

```
        Context           使用        Strategy (介面)
        (使用者)      ─────────→      ┌──────────┐
     QuizService                      │shuffle() │
                                      └──────────┘
                                            ▲
                        ┌───────────────────┴───────────────────┐
                        │                                       │
                 RealRandomizer                         NonRandomizer
                 (生產環境)                             (測試環境)
```

### 專案中的實作：Randomizer 策略

```java
// 1️⃣ 定義策略介面
public interface Randomizer {
    <T> List<T> shuffle(List<T> list);
    <T> Optional<T> chooseOneRandomly(List<T> list);
    int randomInRange(int min, int max);
}

// 2️⃣ 實作策略 1：真實隨機（生產環境）
public class RealRandomizer implements Randomizer {
    private Random rand = new Random();

    @Override
    public <T> List<T> shuffle(List<T> list) {
        List<T> newList = new ArrayList<>(list);
        Collections.shuffle(newList, rand);
        return newList;
    }

    @Override
    public <T> Optional<T> chooseOneRandomly(List<T> list) {
        if (list.isEmpty()) {
            return Optional.empty();
        }
        int index = rand.nextInt(list.size());
        return Optional.of(list.get(index));
    }

    @Override
    public int randomInRange(int min, int max) {
        return rand.nextInt(max - min + 1) + min;
    }
}

// 3️⃣ 實作策略 2：確定性（測試環境）
public class NonRandomizer implements Randomizer {

    @Override
    public <T> List<T> shuffle(List<T> list) {
        return new ArrayList<>(list);  // 不打亂，保持原順序
    }

    @Override
    public <T> Optional<T> chooseOneRandomly(List<T> list) {
        if (list.isEmpty()) {
            return Optional.empty();
        }
        return Optional.of(list.get(0));  // 總是選第一個
    }

    @Override
    public int randomInRange(int min, int max) {
        return min;  // 總是返回最小值
    }
}
```

### 配置不同環境使用不同策略

```java
// 生產環境配置
@Configuration
@Profile("prod")
public class ProductionConfiguration {
    @Bean
    public Randomizer randomizer() {
        return new RealRandomizer();  // 真實隨機
    }
}

// 測試環境配置
@Configuration
@Profile("test")
public class NonProductConfiguration {
    @Bean
    public Randomizer randomizer() {
        return new NonRandomizer();  // 確定性
    }
}
```

### 使用策略

```java
@Service
public class QuizService {
    @Autowired private Randomizer randomizer;  // 注入策略

    public List<Note> getQuizNotes() {
        List<Note> notes = getAllNotes();
        // 使用策略，不需要知道具體實作
        return randomizer.shuffle(notes);
    }

    public Optional<Note> getRandomNote() {
        List<Note> notes = getAllNotes();
        return randomizer.chooseOneRandomly(notes);
    }
}

// 測試時：可預測的結果
@Test
void testGetQuizNotes() {
    // NonRandomizer: shuffle 不改變順序
    List<Note> notes = quizService.getQuizNotes();
    assertThat(notes.get(0).getId(), equalTo(1));  // 總是第一個
}

// 生產環境：真正的隨機
// RealRandomizer: 每次順序都不同
```

### 策略模式的優點

| 優點 | 說明 | 範例 |
|------|------|------|
| **開放封閉** | 新增策略不需修改現有程式碼 | 新增 `FixedRandomizer` |
| **消除 if-else** | 用多型取代條件判斷 | 不需要 `if (mode == "test")` |
| **易於測試** | 每個策略獨立測試 | 測試 `RealRandomizer` |
| **執行時切換** | 可以動態切換策略 | 根據環境選擇策略 |

### 更多策略模式範例

```java
// 支付策略
public interface PaymentStrategy {
    void pay(BigDecimal amount);
}

public class CreditCardStrategy implements PaymentStrategy {
    public void pay(BigDecimal amount) {
        // 信用卡支付邏輯
    }
}

public class PayPalStrategy implements PaymentStrategy {
    public void pay(BigDecimal amount) {
        // PayPal 支付邏輯
    }
}

// 使用
@Service
public class OrderService {
    public void checkout(Order order, PaymentStrategy paymentStrategy) {
        BigDecimal total = order.getTotal();
        paymentStrategy.pay(total);  // 使用策略
    }
}

// 呼叫
orderService.checkout(order, new CreditCardStrategy());
orderService.checkout(order, new PayPalStrategy());
```

## 6.4 倉儲模式（Repository Pattern）

```java
public interface NoteRepository extends CrudRepository<Note, Integer> {
    // Spring Data JPA 自動實作
    List<Note> findByCreator(User creator);
    
    @Query("SELECT n FROM Note n WHERE n.title LIKE :pattern")
    List<Note> searchNotes(@Param("pattern") String pattern);
}
```

**優點**：
- 抽象化資料存取
- 可測試性高
- 切換資料庫容易

## 6.5 SOLID 原則

### S - 單一職責原則

每個類別只有一個改變的理由。

```java
// ✅ 好：職責分明
@Service
public class NoteService {
    // 只負責筆記業務邏輯
}

@Service
public class EmailService {
    // 只負責發送郵件
}
```

### O - 開放封閉原則

對擴充開放，對修改封閉。

```java
// 可以新增新的 Randomizer 實作，無需修改現有程式碼
public interface Randomizer { ... }
class RealRandomizer implements Randomizer { ... }
class TestRandomizer implements Randomizer { ... }  // 新增
```

### L - 里氏替換原則

子類別必須能替換父類別。

```java
public interface ReviewScope {
    Stream<Note> getUnassimilatedNotes();
}

public class UserModel implements ReviewScope {
    // 可以在任何需要 ReviewScope 的地方使用 UserModel
}
```

### I - 介面隔離原則

使用多個專用介面優於單一通用介面。

```java
// ✅ 小而專注的介面
public interface CurrentUserFetcher {
    UserModel getUser();
    String getExternalIdentifier();
}
```

### D - 依賴反轉原則

依賴抽象而非具體實作。

```java
@RestController
public class NoteController {
    private final NoteService noteService;  // 依賴抽象
    
    public NoteController(NoteService noteService) {
        this.noteService = noteService;
    }
}
```

## 下一步

👉 [第七部分：安全機制實作](07-security.md)

學習 Spring Security 和授權機制。
