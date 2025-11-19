# 第五部分：測試策略與實踐 🧪

## 5.1 測試框架介紹

### 專案使用的測試工具

- **JUnit 5 (Jupiter)** - 測試框架
- **Spring Boot Test** - Spring 整合測試
- **Mockito** - Mock 框架
- **Hamcrest** - 斷言庫（主要使用）
- **AssertJ** - 另一個斷言庫

### 測試類型

```
測試金字塔
    ┌───────┐
    │   E2E │  少量 - 慢但全面
    ├───────┤
    │ 整合測試│  中量 - 測試多個元件互動
    ├───────┤
    │ 單元測試│  大量 - 快速且獨立
    └───────┘
```

**專案統計**：
- 單元測試：約 40%
- 整合測試：約 60%
- 總測試檔案：131 個

## 5.2 測試資料建構器模式 ⭐

### 問題：測試資料準備很繁瑣

```java
// ❌ 傳統方式 - 重複且冗長
@Test
void testCreateNote() {
    User user = new User();
    user.setName("Test User");
    userRepository.save(user);
    
    Ownership ownership = new Ownership();
    ownership.setUser(user);
    ownershipRepository.save(ownership);
    
    Notebook notebook = new Notebook();
    notebook.setOwnership(ownership);
    notebookRepository.save(notebook);
    
    Note note = new Note();
    note.setNotebook(notebook);
    note.setTitle("Test");
    noteRepository.save(note);
    
    // 實際測試...
}
```

### 解決方案：測試資料建構器

```java
// ✅ 使用建構器 - 簡潔優雅
@Test
void testCreateNote() {
    Note note = makeMe.aNote("Test")
        .creatorAndOwner(userModel)
        .withNChildren(3)
        .please();
    
    // 實際測試...
}
```

### 建構器實作

```java
// 檔案：testability/MakeMe.java
@Component
public class MakeMe {
    @Autowired ModelFactoryService modelFactoryService;

    public NoteBuilder aNote() {
        return new NoteBuilder(this);
    }
    
    public NoteBuilder aNote(String title) {
        return new NoteBuilder(this).titleConstructor(title);
    }
    
    public UserBuilder aUser() {
        return new UserBuilder(this);
    }
}

// NoteBuilder
public class NoteBuilder extends EntityBuilder<Note> {
    public NoteBuilder titleConstructor(String title) {
        entity.setTopicConstructor(title);
        return this;
    }
    
    public NoteBuilder creatorAndOwner(UserModel userModel) {
        entity.setCreator(userModel.getEntity());
        // 自動建立 notebook
        return this;
    }
    
    public Note please() {
        return please(true);  // 儲存到資料庫
    }
    
    public Note inMemoryPlease() {
        return please(false);  // 不儲存
    }
}
```

## 5.3 整合測試

### 基本結構

```java
@SpringBootTest  // ⭐ 啟動完整 Spring 容器
@ActiveProfiles("test")  // 使用測試設定
@Transactional  // ⭐ 測試後自動回滾
class NoteControllerTests {
    @Autowired ModelFactoryService modelFactoryService;
    @Autowired MakeMe makeMe;
    @MockitoBean EmbeddingService embeddingService;  // Mock 外部服務
    
    NoteController controller;
    UserModel userModel;
    
    @BeforeEach
    void setup() {
        userModel = makeMe.aUser().toModelPlease();
        controller = new NoteController(modelFactoryService, userModel, ...);
    }
    
    @Test
    void shouldCreateNote() {
        // Given
        NoteCreationDTO dto = new NoteCreationDTO();
        dto.setNewTitle("New Note");
        
        // When
        RedirectToNoteResponse response = controller.createNote(dto);
        
        // Then
        assertThat(response.getId(), notNullValue());
    }
}
```

### @Nested 測試組織

```java
@SpringBootTest
@Transactional
class NotebookControllerTests {
    
    @Nested
    class WhenNotebookExists {
        Notebook notebook;
        
        @BeforeEach
        void setupNotebook() {
            notebook = makeMe.aNotebook()
                .creatorAndOwner(userModel)
                .please();
        }
        
        @Test
        void shouldUpdateTitle() {
            // 測試更新標題
        }
        
        @Test
        void shouldDelete() {
            // 測試刪除
        }
    }
    
    @Nested
    class Authorization {
        @Test
        void shouldNotAllowUnauthorizedAccess() {
            // 測試權限
        }
    }
}
```

## 5.4 Mock 策略

### Mock 外部服務

```java
@MockitoBean EmbeddingService embeddingService;

@BeforeEach
void setup() {
    // 設定 Mock 行為
    when(embeddingService.generateEmbedding(any()))
        .thenReturn(List.of(1.0f, 2.0f, 3.0f));
}

@Test
void testWithMock() {
    // 使用 Mock
    embeddingService.generateEmbedding("text");
    
    // 驗證呼叫
    verify(embeddingService).generateEmbedding("text");
}
```

### 自訂 Mock Helper

```java
// 檔案：testability/OpenAIChatCompletionMock.java
public record OpenAIChatCompletionMock(OpenAiApi openAiApi) {
    
    public void mockChatCompletionAndReturnToolCall(Object result, String functionName) {
        // 複雜的 OpenAI 回應 Mock
    }
}

// 使用
OpenAIChatCompletionMock mock = new OpenAIChatCompletionMock(openAiApi);
mock.mockChatCompletionAndReturnToolCall(result, "functionName");
```

## 5.5 斷言模式

### Hamcrest 斷言（主要使用）

```java
import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.*;

// 相等斷言
assertThat(actual, equalTo(expected));
assertThat(actual, is(expected));

// 集合斷言
assertThat(list, hasSize(3));
assertThat(list, contains(item1, item2, item3));
assertThat(list, containsInAnyOrder(item2, item1, item3));
assertThat(list, hasItem(item1));

// 字串斷言
assertThat(str, containsString("hello"));
assertThat(str, startsWith("Hello"));

// 空值斷言
assertThat(value, nullValue());
assertThat(value, notNullValue());
```

### JUnit 5 斷言

```java
assertEquals(expected, actual);
assertTrue(condition);
assertFalse(condition);
assertNull(value);
assertThrows(Exception.class, () -> method());
```

## 5.6 參數化測試

```java
@ParameterizedTest
@CsvSource({
    "moon,            partner of earth,           partner of earth",
    "Sedition,        word sedition means this,   word [...] means this",
    "north / up,      it's on the north or up,    it's on the [...] or [...] side"
})
void clozeDescription(String title, String details, String expected) {
    ClozedString cloze = new ClozedString(details).hide(new NoteTitle(title));
    assertThat(cloze.clozeDetails(), containsString(expected));
}
```

## 下一步

👉 [第六部分：設計模式應用](06-design-patterns.md)

學習專案中使用的設計模式和 SOLID 原則。
