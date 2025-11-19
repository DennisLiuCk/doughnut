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

## 5.7 測試驅動開發（TDD）

### 什麼是 TDD？

**Test-Driven Development**（測試驅動開發）是一種開發方法論，核心思想是：

```
先寫測試 → 寫程式碼 → 重構
```

### TDD 的三個步驟（紅燈-綠燈-重構）

```
🔴 Red（紅燈）：寫一個會失敗的測試
    ↓
🟢 Green（綠燈）：寫最少的程式碼讓測試通過
    ↓
🔵 Refactor（重構）：改善程式碼品質，保持測試通過
    ↓
重複
```

### 實際範例：使用 TDD 開發筆記功能

#### 步驟 1：🔴 紅燈 - 寫測試

```java
@Test
void shouldCreateNoteWithTitle() {
    // Given
    String title = "My First Note";

    // When
    Note note = noteService.createNote(title);

    // Then
    assertThat(note.getTitle(), equalTo(title));
    assertThat(note.getId(), notNullValue());
}
```

**執行測試** → 失敗（因為 `createNote` 方法還不存在）

#### 步驟 2：🟢 綠燈 - 最小實作

```java
// NoteService.java
public Note createNote(String title) {
    Note note = new Note();
    note.setTitle(title);
    note.setId(1);  // 暫時寫死，只為了讓測試通過
    return note;
}
```

**執行測試** → 通過 ✅

#### 步驟 3：🔵 重構 - 改善程式碼

```java
// 改用資料庫儲存
public Note createNote(String title) {
    Note note = new Note();
    note.setTitle(title);
    note.setCreatedAt(new Timestamp(System.currentTimeMillis()));
    return noteRepository.save(note);  // 正確的實作
}
```

**執行測試** → 仍然通過 ✅

#### 步驟 4：繼續新增測試

```java
@Test
void shouldNotCreateNoteWithEmptyTitle() {
    // 測試邊界條件
    assertThrows(IllegalArgumentException.class,
        () -> noteService.createNote(""));
}

@Test
void shouldNotCreateNoteWithNullTitle() {
    assertThrows(IllegalArgumentException.class,
        () -> noteService.createNote(null));
}
```

### TDD 的好處

1. **更好的設計** ⭐⭐⭐
   - 先想測試，會設計更好的 API
   - 避免不必要的複雜性

2. **即時回饋**
   - 立即知道程式碼是否正確
   - 不需要等到整合測試才發現問題

3. **活的文件**
   - 測試就是使用範例
   - 展示如何使用你的程式碼

4. **重構信心**
   - 有測試保護，敢於重構
   - 改進程式碼不怕弄壞功能

5. **減少除錯時間**
   - 問題及早發現
   - 測試失敗直接指向問題所在

### TDD 常見誤區

❌ **誤區 1**：TDD 會讓開發變慢
✅ **事實**：長期來看更快，因為減少除錯和重工時間

❌ **誤區 2**：要達到 100% 覆蓋率
✅ **事實**：專注於重要的業務邏輯，不追求絕對數字

❌ **誤區 3**：所有測試都要先寫
✅ **事實**：核心邏輯使用 TDD，簡單的 getter/setter 可以跳過

## 5.8 測試覆蓋率

### 什麼是測試覆蓋率？

測試覆蓋率 = (被測試執行的程式碼行數 / 總程式碼行數) × 100%

### 覆蓋率類型

1. **行覆蓋率（Line Coverage）**
   - 測試執行過哪些程式碼行

2. **分支覆蓋率（Branch Coverage）**
   - 測試執行過哪些 if/else 分支

3. **方法覆蓋率（Method Coverage）**
   - 測試呼叫過哪些方法

### 使用 JaCoCo 測量覆蓋率

**加入 Gradle 設定**：

```gradle
plugins {
    id 'jacoco'
}

jacoco {
    toolVersion = "0.8.10"
}

test {
    finalizedBy jacocoTestReport
}

jacocoTestReport {
    reports {
        xml.required = true
        html.required = true
    }
}
```

**執行覆蓋率測試**：

```bash
./gradlew test jacocoTestReport

# 查看報告
open build/reports/jacoco/test/html/index.html
```

### 覆蓋率目標

| 程式碼類型 | 建議覆蓋率 | 原因 |
|-----------|----------|------|
| Controller | 60-70% | 整合測試成本高 |
| Service | 80-90% | 核心業務邏輯 |
| Repository | 50-60% | Spring Data JPA 自動實作 |
| Model/Entity | 30-40% | 簡單的 getter/setter |
| Utility | 90-100% | 純函數，容易測試 |

**重要觀念**：
> 高覆蓋率不等於高品質！重點是測試的品質，不是數量。

### 實用的測試覆蓋率檢查

```gradle
jacocoTestCoverageVerification {
    violationRules {
        rule {
            limit {
                minimum = 0.80  // 80% 覆蓋率
            }
        }

        rule {
            element = 'CLASS'
            includes = ['com.odde.doughnut.services.*']
            limit {
                minimum = 0.90  // Service 層要求 90%
            }
        }
    }
}

check.dependsOn jacocoTestCoverageVerification
```

## 5.9 測試最佳實踐

### 1. Given-When-Then 模式

```java
@Test
void shouldReturnUserWhenIdExists() {
    // Given（準備）- 設定測試環境
    User user = makeMe.aUser().withName("Alice").please();

    // When（執行）- 執行要測試的操作
    User found = userService.findById(user.getId());

    // Then（驗證）- 確認結果
    assertThat(found.getName(), equalTo("Alice"));
}
```

### 2. 測試命名規範

```java
// ✅ 好的命名 - 描述行為和預期結果
@Test
void shouldThrowExceptionWhenCreatingNoteWithEmptyTitle()

@Test
void shouldReturnEmptyListWhenUserHasNoNotes()

@Test
void shouldUpdateNoteTitleSuccessfully()

// ❌ 不好的命名 - 不知道在測試什麼
@Test
void test1()

@Test
void testNote()

@Test
void create()
```

### 3. 一個測試只測一件事

```java
// ❌ 不好 - 測試太多東西
@Test
void testNoteOperations() {
    Note note = noteService.createNote("Title");
    note.setDetails("Details");
    noteService.update(note);
    noteService.delete(note);
    // 太多操作，失敗時不知道哪裡錯
}

// ✅ 好 - 分開測試
@Test
void shouldCreateNote() {
    Note note = noteService.createNote("Title");
    assertThat(note.getId(), notNullValue());
}

@Test
void shouldUpdateNoteDetails() {
    Note note = makeMe.aNote().please();
    note.setDetails("New Details");
    noteService.update(note);
    assertThat(note.getDetails(), equalTo("New Details"));
}
```

### 4. 測試要獨立且可重複

```java
// ❌ 不好 - 測試互相依賴
static Note sharedNote;

@Test
void test1_createNote() {
    sharedNote = noteService.createNote("Title");
}

@Test
void test2_updateNote() {
    sharedNote.setTitle("New Title");  // 依賴 test1
}

// ✅ 好 - 每個測試獨立
@Test
void shouldUpdateNote() {
    Note note = makeMe.aNote().please();  // 自己建立測試資料
    note.setTitle("New Title");
    noteService.update(note);
}
```

### 5. 使用有意義的斷言訊息

```java
// ✅ 好 - 失敗時有清楚的訊息
assertThat("筆記標題應該被更新",
    note.getTitle(), equalTo("New Title"));

assertEquals("User count should match",
    expectedCount, actualCount);
```

### 6. 測試邊界條件

```java
@Test
void shouldHandleEdgeCases() {
    // 測試空字串
    assertThrows(Exception.class, () -> service.process(""));

    // 測試 null
    assertThrows(Exception.class, () -> service.process(null));

    // 測試極大值
    service.process("x".repeat(1000));

    // 測試極小值
    service.process("a");
}
```

### 7. 避免測試實作細節

```java
// ❌ 不好 - 測試實作細節
@Test
void shouldCallRepositorySaveMethod() {
    noteService.createNote("Title");
    verify(repository).save(any());  // 測試實作，不是行為
}

// ✅ 好 - 測試行為結果
@Test
void shouldPersistNoteToDatabase() {
    Note note = noteService.createNote("Title");
    Note found = noteRepository.findById(note.getId()).get();
    assertThat(found, notNullValue());  // 驗證實際結果
}
```

## 5.10 何時該寫什麼類型的測試？

### 決策樹

```
需要測試的功能
    │
    ├─ 純邏輯運算、無依賴？
    │   → 單元測試
    │
    ├─ 需要與資料庫互動？
    │   → 整合測試（@SpringBootTest + @Transactional）
    │
    ├─ 需要測試 HTTP API？
    │   → 整合測試 + MockMvc
    │
    ├─ 需要測試完整流程（前後端）？
    │   → E2E 測試
    │
    └─ 性能相關？
        → 效能測試（JMeter, Gatling）
```

### 測試金字塔策略

本專案的測試分布：

```
          /\
         /E2E\      10% - 慢但全面
        /------\
       /整合測試\    60% - 測試元件互動
      /----------\
     /  單元測試  \   30% - 快速回饋
    /--------------\
```

## 5.11 常見測試錯誤

### 錯誤 1：測試過於脆弱

```java
// ❌ 脆弱 - 任何順序改變都會失敗
@Test
void shouldReturnAllUsers() {
    List<User> users = userService.findAll();
    assertThat(users.get(0).getName(), equalTo("Alice"));
    assertThat(users.get(1).getName(), equalTo("Bob"));
}

// ✅ 強健 - 不依賴順序
@Test
void shouldReturnAllUsers() {
    List<User> users = userService.findAll();
    assertThat(users, hasSize(2));
    assertThat(users, hasItem(hasProperty("name", equalTo("Alice"))));
}
```

### 錯誤 2：過度 Mock

```java
// ❌ 過度 Mock - 幾乎什麼都沒測試
@Test
void test() {
    when(repository.findById(1)).thenReturn(Optional.of(user));
    when(user.getName()).thenReturn("Alice");
    when(service.process(user)).thenReturn("OK");
    // 全部都是 mock，沒有真實邏輯
}

// ✅ 適度 Mock - 只 mock 外部依賴
@Test
void shouldProcessUser() {
    User realUser = new User("Alice");  // 真實物件
    when(externalApiClient.validate(realUser))
        .thenReturn(true);  // 只 mock 外部 API
    String result = service.process(realUser);
    assertThat(result, equalTo("OK"));
}
```

### 錯誤 3：測試中有複雜邏輯

```java
// ❌ 測試太複雜
@Test
void test() {
    for (int i = 0; i < 10; i++) {
        if (i % 2 == 0) {
            // 複雜的邏輯
        }
    }
    // 測試本身需要測試！
}

// ✅ 測試簡單直接
@Test
void shouldProcessEvenNumbers() {
    int result = service.processEvenNumbers(Arrays.asList(2, 4, 6));
    assertThat(result, equalTo(12));
}
```

## 下一步

👉 [第六部分：設計模式應用](06-design-patterns.md)

學習專案中使用的設計模式和 SOLID 原則。
