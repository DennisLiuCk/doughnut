# 第三部分：資料持久化層設計 💾

## 3.1 JPA 與 Hibernate 基礎

### 什麼是 ORM？

**ORM（Object-Relational Mapping）** = 物件關係映射

**作用**：將 Java 物件自動映射到資料庫表格

```
Java 物件              資料庫表
─────────────────      ─────────────────
Note.java        <──>  note 表
├─ id                  ├─ id
├─ title               ├─ topic_constructor
├─ details             ├─ details
└─ createdAt           └─ created_at
```

### JPA vs Hibernate

- **JPA**（Java Persistence API）：規範/介面
- **Hibernate**：JPA 的實作

類比：JPA 是介面，Hibernate 是實作類別

### 實體類別基礎

```java
// 檔案：entities/Note.java:40
@Entity  // ⭐ 標記為 JPA 實體
@Table(name = "note")  // 對應的資料庫表名
public class Note {

    @Id  // 主鍵
    @GeneratedValue(strategy = GenerationType.IDENTITY)  // 自動遞增
    private Integer id;

    @Column(name = "topic_constructor", length = 150)  // 欄位映射
    @Size(max = 150)
    private String title;

    @Column(name = "details", columnDefinition = "TEXT")
    private String details;

    @Column(name = "created_at")
    private Timestamp createdAt;

    // Getters and Setters...
}
```

### 常用 JPA 註解

| 註解 | 說明 | 範例 |
|------|------|------|
| `@Entity` | 標記為實體 | 必須有 |
| `@Table(name="xxx")` | 指定表名 | 預設用類別名 |
| `@Id` | 主鍵 | 必須有 |
| `@GeneratedValue` | 主鍵產生策略 | IDENTITY=自動遞增 |
| `@Column` | 欄位映射 | 指定欄位名稱、長度等 |
| `@Temporal` | 日期時間類型 | DATE/TIME/TIMESTAMP |
| `@Enumerated` | 列舉類型 | STRING/ORDINAL |

## 3.2 實體關係映射

### 一對多（One-to-Many）

**場景**：一個 Notebook 有多個 Note

```java
// Notebook.java - "一"的一方
@Entity
public class Notebook {
    @OneToMany(mappedBy = "notebook", cascade = CascadeType.DETACH)
    private List<Note> notes = new ArrayList<>();
}

// Note.java - "多"的一方
@Entity
public class Note {
    @ManyToOne
    @JoinColumn(name = "notebook_id")
    private Notebook notebook;
}
```

**資料庫結構**：
```sql
notebook 表          note 表
+----+             +----+--------------+
| id |             | id | notebook_id  | ← 外鍵
+----+             +----+--------------+
| 1  |←────────────| 1  | 1            |
| 2  |             | 2  | 1            |
                   | 3  | 2            |
```

### 多對一（Many-to-One）

```java
@Entity
public class Note {
    @ManyToOne(cascade = CascadeType.PERSIST)
    @JoinColumn(name = "creator_id")
    private User creator;  // 多個 Note 屬於一個 User
}
```

### 一對一（One-to-One）

```java
// User.java
@Entity
public class User {
    @OneToOne(mappedBy = "user", cascade = CascadeType.ALL)
    @PrimaryKeyJoinColumn
    private Ownership ownership;  // 使用相同的主鍵
}

// Ownership.java
@Entity
public class Ownership {
    @OneToOne
    @MapsId
    @JoinColumn(name = "user_id")
    private User user;
}
```

### 多對多（Many-to-Many）

**場景**：User 和 Circle 的關係（一個使用者可以加入多個圈子，一個圈子有多個使用者）

```java
// User.java
@Entity
public class User {
    @ManyToMany
    @JoinTable(
        name = "circle_user",  // 中間表名稱
        joinColumns = @JoinColumn(name = "user_id"),
        inverseJoinColumns = @JoinColumn(name = "circle_id")
    )
    private List<Circle> circles = new ArrayList<>();
}
```

**資料庫結構**：
```sql
user 表      circle_user 表（中間表）   circle 表
+----+      +--------+-----------+     +----+
| id |      |user_id |circle_id  |     | id |
+----+      +--------+-----------+     +----+
| 1  |←─────| 1      | 10        |─────→| 10 |
| 2  |      | 1      | 11        |      | 11 |
           | 2      | 10        |
```

### 級聯操作（Cascade）

```java
@OneToMany(cascade = CascadeType.ALL)  // 所有操作都級聯
private List<Note> notes;

// 常用級聯類型：
// CascadeType.PERSIST  - 儲存時級聯
// CascadeType.MERGE    - 更新時級聯
// CascadeType.REMOVE   - 刪除時級聯
// CascadeType.DETACH   - 分離時級聯
// CascadeType.ALL      - 所有操作級聯
```

**範例**：
```java
Notebook notebook = new Notebook();
Note note = new Note();
notebook.getNotes().add(note);

entityManager.persist(notebook);  // note 也會一起儲存（如果設定 CascadeType.PERSIST）
```

## 3.3 Repository 模式

### Spring Data JPA 的魔法

只需定義介面，Spring 自動實作！

```java
// 檔案：entities/repositories/NoteRepository.java:13
public interface NoteRepository extends CrudRepository<Note, Integer> {
    // ⭐ 不需要寫實作，Spring 自動產生！
}
```

### 基本 CRUD 方法（自動繼承）

```java
// CrudRepository 提供的方法：
save(entity)          // 儲存或更新
findById(id)          // 根據 ID 查詢
findAll()             // 查詢所有
deleteById(id)        // 根據 ID 刪除
count()               // 計數
existsById(id)        // 是否存在
```

### 方法名稱查詢（Query Methods）

Spring 根據方法名稱自動產生查詢：

```java
public interface UserRepository extends CrudRepository<User, Integer> {
    // 自動產生：SELECT * FROM user WHERE external_identifier = ?
    User findByExternalIdentifier(String externalIdentifier);

    // SELECT * FROM user WHERE name = ? AND age = ?
    List<User> findByNameAndAge(String name, Integer age);

    // SELECT * FROM user WHERE name LIKE ?
    List<User> findByNameContaining(String keyword);

    // SELECT COUNT(*) FROM user WHERE status = ?
    long countByStatus(String status);
}
```

**命名規則**：

| 關鍵字 | 範例 | SQL |
|--------|------|-----|
| `findBy` | `findByName(String name)` | `WHERE name = ?` |
| `And` | `findByNameAndAge(...)` | `WHERE name = ? AND age = ?` |
| `Or` | `findByNameOrEmail(...)` | `WHERE name = ? OR email = ?` |
| `Is, Equals` | `findByAgeIs(Integer age)` | `WHERE age = ?` |
| `Between` | `findByAgeBetween(int start, int end)` | `WHERE age BETWEEN ? AND ?` |
| `LessThan` | `findByAgeLessThan(int age)` | `WHERE age < ?` |
| `GreaterThan` | `findByAgeGreaterThan(int age)` | `WHERE age > ?` |
| `Like` | `findByNameLike(String pattern)` | `WHERE name LIKE ?` |
| `Containing` | `findByNameContaining(String str)` | `WHERE name LIKE %?%` |
| `OrderBy` | `findByAgeOrderByNameDesc(int age)` | `ORDER BY name DESC` |

### 自訂查詢（@Query）

#### JPQL 查詢

```java
// 檔案：entities/repositories/NoteRepository.java
public interface NoteRepository extends CrudRepository<Note, Integer> {

    // JPQL - 使用實體名稱和屬性
    @Query("SELECT n FROM Note n WHERE n.topicConstructor = :key")
    Note findFirstByTitle(@Param("key") String key);

    // 複雜查詢
    @Query("SELECT n FROM Note n " +
           "JOIN n.notebook.subscriptions s " +
           "WHERE s.user.id = :userId AND n.deletedAt IS NULL")
    List<Note> findSubscribedNotes(@Param("userId") Integer userId);
}
```

#### 原生 SQL 查詢

```java
// 檔案：entities/repositories/MemoryTrackerRepository.java
public interface MemoryTrackerRepository extends CrudRepository<MemoryTracker, Integer> {

    // 原生 SQL
    @Query(value = "SELECT * FROM memory_tracker " +
                   "WHERE user_id = :userId " +
                   "ORDER BY assimilated_at DESC LIMIT 100",
           nativeQuery = true)
    List<MemoryTracker> findLast100ByUser(@Param("userId") Integer userId);
}
```

#### 更新查詢

```java
@Modifying  // 標記為更新查詢
@Transactional  // 必須在事務中執行
@Query("UPDATE Note n SET n.deletedAt = :timestamp WHERE n.id = :noteId")
void softDelete(@Param("noteId") Integer noteId, @Param("timestamp") Timestamp timestamp);
```

### 查詢結果處理

#### 使用 Optional

```java
Optional<Note> findById(Integer id);

// 使用方式
Optional<Note> noteOpt = noteRepository.findById(123);
if (noteOpt.isPresent()) {
    Note note = noteOpt.get();
} else {
    throw new NotFoundException();
}

// 或者
Note note = noteRepository.findById(123)
    .orElseThrow(() -> new NotFoundException());
```

#### 使用 Stream（大資料集）

```java
@Query("SELECT n FROM Note n WHERE n.notebook.id = :notebookId")
Stream<Note> findByNotebookId(@Param("notebookId") Integer notebookId);

// 使用方式（記得關閉 Stream）
try (Stream<Note> stream = noteRepository.findByNotebookId(123)) {
    stream.forEach(note -> processNote(note));
}
```

#### 分頁查詢

```java
// 使用 Pageable
@Query("SELECT n FROM Note n WHERE n.deletedAt IS NULL")
Page<Note> findAllActive(Pageable pageable);

// 使用方式
Pageable pageable = PageRequest.of(0, 10, Sort.by("createdAt").descending());
Page<Note> page = noteRepository.findAllActive(pageable);

List<Note> notes = page.getContent();  // 當前頁資料
int totalPages = page.getTotalPages();  // 總頁數
long totalElements = page.getTotalElements();  // 總筆數
```

## 3.4 資料庫遷移 - Flyway

### 為什麼需要資料庫遷移工具？

**問題場景**：
- 開發環境、測試環境、生產環境的資料庫 schema 不一致
- 團隊協作時，每個人的本地資料庫不一樣
- 無法追蹤資料庫變更歷史
- 部署時需要手動執行 SQL

**解決方案**：Flyway 資料庫版本控制

### Flyway 工作原理

```
1. 掃描 migration 目錄
   ↓
2. 檢查 flyway_schema_history 表
   ↓
3. 執行未執行過的遷移檔案
   ↓
4. 記錄到 flyway_schema_history
```

### 遷移檔案命名規則

```
V<版本號>__<描述>.sql

範例：
V10000063__baseline.sql          # 基準版本
V200000101__create_circles.sql   # 建立圈子表
V200000196__create_note_embeddings.sql
```

**規則**：
- 以 `V` 開頭（代表 Versioned）
- 版本號遞增（例如：200000101, 200000102...）
- 雙底線 `__` 分隔版本號和描述
- 描述用底線分隔單字
- 副檔名 `.sql`

### 遷移檔案範例

#### 建立表格

```sql
-- V200000196__create_note_embeddings.sql
CREATE TABLE note_embeddings (
  id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  note_id BIGINT NOT NULL,
  kind ENUM('TITLE','DETAILS') NOT NULL,
  embedding_raw VARBINARY(6144) NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_note_id (note_id),
  FOREIGN KEY (note_id) REFERENCES note(id) ON DELETE CASCADE
);
```

#### 修改表格

```sql
-- V200000181__update_memory_tracker_unique_constraint.sql
ALTER TABLE memory_tracker DROP INDEX user_note;
ALTER TABLE memory_tracker 
  ADD UNIQUE KEY user_note_spelling (user_id, note_id, spelling);
```

#### 新增欄位

```sql
-- V200000105__add_daily_assimilation_count.sql
ALTER TABLE user 
  ADD COLUMN daily_assimilation_count INT DEFAULT 0;
```

### Flyway 配置

```yaml
# application.yml
spring:
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true
    baseline-version: 10000063
    clean-on-validation-error: true  # 測試環境
    clean-disabled: true              # 生產環境
```

### 環境差異化配置

專案的特色用法：使用 placeholders 處理環境差異

```yaml
# 測試環境
spring:
  flyway:
    placeholders:
      embedding_column: "embedding_raw VARBINARY(6144) NOT NULL"

# 生產環境
spring:
  flyway:
    placeholders:
      embedding_column: "embedding VECTOR(1536) USING VARBINARY NOT NULL"
```

```sql
-- 遷移檔案中使用 placeholder
CREATE TABLE note_embeddings (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  note_id BIGINT NOT NULL,
  ${embedding_column}  -- 根據環境替換為不同的定義
);
```

### 自訂 Flyway 執行時機

```java
// 檔案：configs/FlyWayFreeVersionRealMigration.java
@Configuration
@Profile({"!test"})  // 測試環境以外
public class FlyWayFreeVersionRealMigration {
    @Autowired Flyway flyway;

    @EventListener(ApplicationReadyEvent.class)
    public void actualMigration() {
        flyway.repair();  // 修復 schema history
        flyway.migrate(); // 執行遷移
    }
}
```

## 3.5 深入理解：JPA 實體生命週期與 Session 管理

### JPA 實體的四種狀態

JPA 實體在其生命週期中會經歷四種狀態：

```
┌──────────────┐
│   Transient  │  暫態（新建）
│  (New)       │  - 剛用 new 建立
│              │  - 還沒有 ID
└──────────────┘  - 不在 Session 中
       │
       │ persist()
       ↓
┌──────────────┐
│   Persistent │  持久態（受管理）
│  (Managed)   │  - 有 ID
│              │  - 在 Session 中
└──────────────┘  - 變更會同步到 DB
       │
       │ detach() / clear() / close()
       ↓
┌──────────────┐
│   Detached   │  遊離態（分離）
│              │  - 有 ID
│              │  - 不在 Session 中
└──────────────┘  - 變更不會同步
       │
       │ remove()
       ↓
┌──────────────┐
│   Removed    │  刪除態
│              │  - 標記為刪除
└──────────────┘  - commit 時從 DB 刪除
```

### 實體狀態轉換的實際範例

```java
@Service
public class NoteLifecycleDemo {

    @Autowired private EntityManager entityManager;
    @Autowired private NoteRepository noteRepository;

    @Transactional
    public void demonstrateLifecycle() {

        // 1️⃣ Transient（暫態）- 剛建立的物件
        Note note = new Note();
        note.setTitle("My Note");
        System.out.println("是否在 Session 中: " + entityManager.contains(note));
        // 輸出：false
        // note 沒有 ID，任何變更不會影響資料庫

        // 2️⃣ Persistent（持久態）- 儲存到資料庫
        entityManager.persist(note);
        System.out.println("是否在 Session 中: " + entityManager.contains(note));
        // 輸出：true
        // note 現在有 ID，被 Session 管理

        // ⚡ 重要：在持久態時，任何變更會自動同步
        note.setTitle("Updated Title");
        // 不需要呼叫 save()！
        // 在 Transaction commit 時，Hibernate 會自動執行 UPDATE

        // 檢查是否有待執行的變更
        boolean hasPendingChanges = entityManager.unwrap(Session.class).isDirty();
        System.out.println("有待執行的變更: " + hasPendingChanges);  // true

        // 3️⃣ Detached（遊離態）- 從 Session 移除
        entityManager.detach(note);
        System.out.println("是否在 Session 中: " + entityManager.contains(note));
        // 輸出：false

        // 現在變更不會同步
        note.setTitle("This will NOT be saved");
        // Transaction commit 時不會執行 UPDATE

        // 4️⃣ 重新附加到 Session
        note = entityManager.merge(note);  // 回到 Persistent 狀態
        System.out.println("是否在 Session 中: " + entityManager.contains(note));
        // 輸出：true

        // 5️⃣ Removed（刪除態）
        entityManager.remove(note);
        // Transaction commit 時會執行 DELETE
    }
}
```

### 深入理解：Hibernate Session 管理

#### 什麼是 Session？

Hibernate Session 是：
- 資料庫連接的抽象
- 實體的一級快取
- 追蹤實體變更的機制

```
┌────────────────────────────────────────────┐
│           Hibernate Session                │
│                                            │
│  ┌──────────────────────────────────┐    │
│  │    一級快取 (First-Level Cache)   │    │
│  │                                   │    │
│  │  Note(id=1) ───→ [快取的物件]     │    │
│  │  User(id=5) ───→ [快取的物件]     │    │
│  │                                   │    │
│  └──────────────────────────────────┘    │
│                                            │
│  ┌──────────────────────────────────┐    │
│  │    Dirty Checking                 │    │
│  │    (追蹤物件變更)                  │    │
│  │                                   │    │
│  │  Note(id=1): title 改變了         │    │
│  │  → 需要執行 UPDATE                 │    │
│  └──────────────────────────────────┘    │
│                                            │
└────────────────────────────────────────────┘
                    ↓
            Transaction commit
                    ↓
         ┌──────────────────┐
         │  執行 SQL：       │
         │  UPDATE note...  │
         └──────────────────┘
```

#### Session 的作用域

```java
// ❌ 錯誤的做法：Session 已關閉
@Service
public class BadNoteService {

    @Transactional
    public Note getNote(Integer id) {
        return noteRepository.findById(id).get();
    }  // ⚠️ @Transactional 方法結束，Session 關閉

    public void printNoteDetails(Integer id) {
        Note note = getNote(id);
        // ❌ Session 已關閉
        note.getNotebook().getTitle();  // LazyInitializationException!
    }
}

// ✅ 正確的做法：在 Session 內完成所有操作
@Service
public class GoodNoteService {

    @Transactional
    public void printNoteDetails(Integer id) {
        Note note = noteRepository.findById(id).get();
        // ✅ Session 還開著
        String notebookTitle = note.getNotebook().getTitle();
        System.out.println(notebookTitle);
    }  // Session 關閉，但已經載入所需資料
}
```

### 深入理解：事務管理（Transaction Management）

#### 什麼是事務（Transaction）？

事務是一組資料庫操作，要嘛全部成功，要嘛全部失敗。

**ACID 特性**：

| 特性 | 說明 | 範例 |
|------|------|------|
| **A**tomicity（原子性） | 全部成功或全部失敗 | 轉帳：扣款和存款必須都成功 |
| **C**onsistency（一致性） | 資料保持一致狀態 | 餘額總和不變 |
| **I**solation（隔離性） | 事務之間互不影響 | 兩個人同時轉帳不會衝突 |
| **D**urability（持久性） | 提交後永久保存 | 系統崩潰後資料仍在 |

#### @Transactional 的工作原理

```java
@Service
public class NoteService {

    @Autowired private NoteRepository noteRepository;
    @Autowired private LogRepository logRepository;

    @Transactional  // ⭐ Spring AOP 魔法
    public void createNoteWithLog(String title) {
        // 1. Spring 開始事務：BEGIN TRANSACTION

        Note note = new Note();
        note.setTitle(title);
        noteRepository.save(note);
        // 執行：INSERT INTO note (title) VALUES (?)

        Log log = new Log();
        log.setMessage("Created note: " + title);
        logRepository.save(log);
        // 執行：INSERT INTO log (message) VALUES (?)

        // 2. 方法正常結束：COMMIT
        //    - 所有變更永久保存到資料庫
        //    - Session 關閉
    }
}

// 如果發生異常會怎樣？
@Transactional
public void createNoteWithError(String title) {
    Note note = new Note();
    note.setTitle(title);
    noteRepository.save(note);  // INSERT 已執行（但還沒 COMMIT）

    if (title.contains("error")) {
        throw new RuntimeException("Error!");
        // 3. 拋出異常：ROLLBACK
        //    - 回滾所有變更
        //    - note 不會被儲存到資料庫
    }
}
```

#### 事務傳播行為（Transaction Propagation）

```java
@Service
public class NoteService {

    @Autowired private LogService logService;

    // 場景 1：預設行為（REQUIRED）
    @Transactional
    public void createNoteWithLog(String title) {
        Note note = createNote(title);
        logService.log("Created: " + title);  // 使用相同的事務
    }
}

@Service
public class LogService {

    // REQUIRED（預設）：如果已有事務，就加入；否則新建
    @Transactional(propagation = Propagation.REQUIRED)
    public void log(String message) {
        Log log = new Log();
        log.setMessage(message);
        logRepository.save(log);
    }

    // REQUIRES_NEW：總是新建事務（獨立的事務）
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void logIndependent(String message) {
        // 即使外部事務失敗，這個 log 仍會被儲存
        Log log = new Log();
        log.setMessage(message);
        logRepository.save(log);
    }
}
```

**傳播行為對照表**：

| 傳播行為 | 說明 | 使用場景 |
|---------|------|---------|
| `REQUIRED`（預設） | 有事務就加入，沒有就新建 | 大部分情況 |
| `REQUIRES_NEW` | 總是新建獨立事務 | 審計日誌（不應受主事務影響） |
| `SUPPORTS` | 有事務就加入，沒有就不用 | 唯讀操作 |
| `NOT_SUPPORTED` | 不在事務中執行 | 長時間操作 |
| `MANDATORY` | 必須在事務中，否則拋出異常 | 確保在事務中執行 |
| `NEVER` | 不能在事務中，否則拋出異常 | - |

#### 事務回滾規則

```java
@Service
public class NoteService {

    // 預設：RuntimeException 和 Error 會回滾
    @Transactional
    public void create1(String title) {
        noteRepository.save(new Note(title));
        throw new RuntimeException();  // ✅ 回滾
    }

    // checked exception 預設不回滾！
    @Transactional
    public void create2(String title) throws Exception {
        noteRepository.save(new Note(title));
        throw new Exception();  // ❌ 不回滾（note 仍會被儲存）
    }

    // 自訂回滾規則
    @Transactional(rollbackFor = Exception.class)
    public void create3(String title) throws Exception {
        noteRepository.save(new Note(title));
        throw new Exception();  // ✅ 回滾
    }

    // 指定不回滾的異常
    @Transactional(noRollbackFor = IllegalArgumentException.class)
    public void create4(String title) {
        noteRepository.save(new Note(title));
        throw new IllegalArgumentException();  // ❌ 不回滾
    }
}
```

#### @Transactional 的常見陷阱

**陷阱 1：在同一個類別內部呼叫**

```java
@Service
public class NoteService {

    // ❌ 不會有事務！
    public void publicMethod() {
        this.transactionalMethod();  // 直接呼叫，繞過 AOP 代理
    }

    @Transactional
    private void transactionalMethod() {
        // 事務不會生效！
    }
}

// ✅ 解決方案：通過 Spring 代理呼叫
@Service
public class NoteService {

    @Autowired private NoteService self;  // 注入自己

    public void publicMethod() {
        self.transactionalMethod();  // 通過代理呼叫
    }

    @Transactional
    public void transactionalMethod() {
        // 事務正常工作
    }
}
```

**陷阱 2：在 private 方法上使用**

```java
@Service
public class NoteService {

    // ❌ 不會生效（Spring AOP 無法代理 private 方法）
    @Transactional
    private void createNote() {
        // ...
    }

    // ✅ 必須是 public
    @Transactional
    public void createNote() {
        // ...
    }
}
```

**陷阱 3：捕獲異常但不重新拋出**

```java
@Service
public class NoteService {

    // ❌ 事務不會回滾
    @Transactional
    public void createNote(String title) {
        try {
            noteRepository.save(new Note(title));
            throw new RuntimeException("Error!");
        } catch (Exception e) {
            // 異常被捕獲，Spring 認為方法正常結束
            // 事務會 COMMIT！
        }
    }

    // ✅ 重新拋出異常
    @Transactional
    public void createNoteCorrect(String title) {
        try {
            noteRepository.save(new Note(title));
            someOperationThatMightFail();
        } catch (Exception e) {
            log.error("Failed to create note", e);
            throw e;  // 重新拋出，讓 Spring 回滾事務
        }
    }
}
```

### 實戰技巧：如何除錯事務問題

#### 1. 啟用事務日誌

```yaml
# application.yml
logging:
  level:
    org.springframework.transaction: DEBUG
    org.springframework.orm.jpa: DEBUG
    org.hibernate.SQL: DEBUG
    org.hibernate.type.descriptor.sql.BasicBinder: TRACE
```

**日誌輸出範例**：
```
Creating new transaction: PROPAGATION_REQUIRED
Opened new EntityManager
Exposing JPA transaction as JDBC
Committing JPA transaction on EntityManager
Closing JPA EntityManager
```

#### 2. 使用 TransactionSynchronizationManager

```java
@Service
public class NoteService {

    @Transactional
    public void createNote(String title) {
        // 檢查是否在事務中
        boolean isActive = TransactionSynchronizationManager.isActualTransactionActive();
        System.out.println("是否在事務中: " + isActive);

        // 取得當前事務名稱
        String txName = TransactionSynchronizationManager.getCurrentTransactionName();
        System.out.println("事務名稱: " + txName);

        // 檢查是否唯讀
        boolean isReadOnly = TransactionSynchronizationManager.isCurrentTransactionReadOnly();
        System.out.println("是否唯讀: " + isReadOnly);

        noteRepository.save(new Note(title));
    }
}
```

## 3.5.1 JPA 進階功能

### 嵌入式物件（@Embeddable）

```java
// 值物件
@Embeddable
public class RecallSetting {
    @Column(name = "remember_spelling")
    private Boolean rememberSpelling = false;

    @Column(name = "skip_memory_tracking")
    private Boolean skipMemoryTracking = false;

    @Column(name = "level")
    private Integer level = 0;
}

// 使用嵌入式物件
@Entity
public class Note {
    @Embedded
    private RecallSetting recallSetting = new RecallSetting();
}
```

**優點**：
- 將相關欄位組織在一起
- 可重用
- 不需要額外的表

### 屬性轉換器（@Converter）

```java
// 檔案：entities/converters/MCQToJsonConverter.java
@Converter
public class MCQToJsonConverter 
    implements AttributeConverter<MultipleChoicesQuestion, String> {

    private final ObjectMapper objectMapper = new ObjectMapper();

    @Override
    public String convertToDatabaseColumn(MultipleChoicesQuestion attribute) {
        return objectMapper.writeValueAsString(attribute);
    }

    @Override
    public MultipleChoicesQuestion convertToEntityAttribute(String dbData) {
        return objectMapper.readValue(dbData, MultipleChoicesQuestion.class);
    }
}

// 使用轉換器
@Entity
public class AssessmentQuestionInstance {
    @Convert(converter = MCQToJsonConverter.class)
    @Column(columnDefinition = "JSON")
    private MultipleChoicesQuestion correctAnswers;
}
```

### 軟刪除模式

```java
@Entity
public class Note {
    @Column(name = "deleted_at")
    private Timestamp deletedAt;

    // 過濾已刪除的項目
    @SQLRestriction(value = "deleted_at is null")
    
    // 軟刪除方法
    public void softDelete(Timestamp timestamp) {
        this.deletedAt = timestamp;
    }
}

// Service 層
public void deleteNote(Note note) {
    note.softDelete(new Timestamp(System.currentTimeMillis()));
    noteRepository.save(note);
}
```

### 生命週期回呼（Lifecycle Callbacks）

```java
@Entity
public class Note {
    @Column(name = "created_at")
    private Timestamp createdAt;

    @Column(name = "updated_at")
    private Timestamp updatedAt;

    @PrePersist  // 儲存前執行
    public void onCreate() {
        createdAt = new Timestamp(System.currentTimeMillis());
        updatedAt = createdAt;
    }

    @PreUpdate  // 更新前執行
    public void onUpdate() {
        updatedAt = new Timestamp(System.currentTimeMillis());
    }
}
```

### 樂觀鎖定（Optimistic Locking）

```java
@Entity
public class Note {
    @Version  // 版本欄位
    private Long version;
}

// 使用時
Note note1 = noteRepository.findById(1).get();  // version = 1
Note note2 = noteRepository.findById(1).get();  // version = 1

note1.setTitle("Title 1");
noteRepository.save(note1);  // 成功，version = 2

note2.setTitle("Title 2");
noteRepository.save(note2);  // 拋出 OptimisticLockException
```

## 3.6 效能最佳化

### N+1 查詢問題

#### 什麼是 N+1 問題？

N+1 查詢問題是 ORM 框架中最常見的效能問題之一。

**問題場景**：
```java
// 查詢所有 Notebook（1 個查詢）
List<Notebook> notebooks = notebookRepository.findAll();

// 對每個 Notebook 查詢其 Notes - 產生 N 個額外查詢！
for (Notebook notebook : notebooks) {
    List<Note> notes = notebook.getNotes();  // 每次都查詢資料庫
}
```

**實際執行的 SQL**：
```sql
-- 第 1 個查詢
SELECT * FROM notebook;  -- 假設返回 100 筆

-- 接下來的 100 個查詢（N=100）
SELECT * FROM note WHERE notebook_id = 1;
SELECT * FROM note WHERE notebook_id = 2;
SELECT * FROM note WHERE notebook_id = 3;
...
SELECT * FROM note WHERE notebook_id = 100;

總共：1 + 100 = 101 個查詢！
```

**視覺化說明**：

```
你的程式碼                        實際資料庫查詢
────────────                      ──────────────

notebooks = findAll()      ──→    SELECT * FROM notebook
                                  返回：[notebook1, notebook2, notebook3]

for notebook in notebooks:

  notebook1.getNotes()     ──→    SELECT * FROM note WHERE notebook_id=1

  notebook2.getNotes()     ──→    SELECT * FROM note WHERE notebook_id=2

  notebook3.getNotes()     ──→    SELECT * FROM note WHERE notebook_id=3

問題：如果有 1000 個 notebook，就會執行 1001 次查詢！
```

#### 解決方案 1：JOIN FETCH

使用 JPQL 的 `JOIN FETCH` 一次載入所有關聯資料：

```java
public interface NotebookRepository extends CrudRepository<Notebook, Integer> {

    @Query("SELECT n FROM Notebook n JOIN FETCH n.notes")
    List<Notebook> findAllWithNotes();
}

// 使用
List<Notebook> notebooks = notebookRepository.findAllWithNotes();
for (Notebook notebook : notebooks) {
    List<Note> notes = notebook.getNotes();  // 不會觸發查詢，已經載入！
}
```

**執行的 SQL**（只有 1 個查詢）：
```sql
SELECT n.*, note.*
FROM notebook n
LEFT JOIN note ON note.notebook_id = n.id
```

#### 解決方案 2：EntityGraph

使用 `@EntityGraph` 註解：

```java
public interface NotebookRepository extends CrudRepository<Notebook, Integer> {

    @EntityGraph(attributePaths = {"notes"})
    List<Notebook> findAll();

    // 載入多層關聯
    @EntityGraph(attributePaths = {"notes", "notes.creator"})
    List<Notebook> findAllWithNotesAndCreators();
}
```

#### 如何檢測 N+1 問題？

**方法 1：啟用 SQL 日誌**

```yaml
# application.yml
spring:
  jpa:
    show-sql: true  # 顯示 SQL
    properties:
      hibernate:
        format_sql: true  # 格式化 SQL
        use_sql_comments: true  # 顯示註解
```

**方法 2：使用 Hibernate Statistics**

```java
@Configuration
public class HibernateConfig {
    @Bean
    public HibernatePropertiesCustomizer hibernateStatistics() {
        return (properties) -> {
            properties.put("hibernate.generate_statistics", "true");
        };
    }
}

// 在程式碼中檢查
Statistics stats = entityManager.unwrap(Session.class)
    .getSessionFactory()
    .getStatistics();

System.out.println("查詢次數: " + stats.getQueryExecutionCount());
```

### 深入理解：延遲載入 vs 急切載入

#### 延遲載入（Lazy Loading）原理

**什麼是延遲載入？**
- 資料不會立即從資料庫載入
- 只有在真正訪問時才查詢
- 使用代理（Proxy）物件實現

```java
@Entity
public class Notebook {
    @OneToMany(fetch = FetchType.LAZY)  // 延遲載入
    private List<Note> notes;
}

// 使用時
Notebook notebook = notebookRepository.findById(1).get();
// 此時執行：SELECT * FROM notebook WHERE id = 1
// notes 是一個代理物件，還沒有真正從資料庫載入

String title = notebook.getTitle();  // ✅ 不觸發查詢

List<Note> notes = notebook.getNotes();  // ⚡ 現在才查詢！
// 執行：SELECT * FROM note WHERE notebook_id = 1
```

**延遲載入的實作機制**：

```
實際的 Notebook 物件              Hibernate 建立的代理物件
────────────────────              ──────────────────────
┌─────────────────┐              ┌─────────────────┐
│ Notebook        │              │ Notebook$Proxy  │
├─────────────────┤              ├─────────────────┤
│ id = 1          │◄─────────────│ target = null   │
│ title = "Java"  │              │                 │
│ notes = ???     │              │ getNotes() {    │
└─────────────────┘              │   if (target==null) {
                                 │     // 查詢資料庫
                                 │     target = loadFromDB()
                                 │   }
                                 │   return target.getNotes()
                                 │ }                 │
                                 └─────────────────┘
```

#### LazyInitializationException 問題

**常見錯誤**：
```java
@Transactional
public Notebook getNotebook(Integer id) {
    return notebookRepository.findById(id).get();
}  // ⚠️ Transaction 結束，Session 關閉

// Controller 中
Notebook notebook = notebookService.getNotebook(1);
List<Note> notes = notebook.getNotes();
// ❌ LazyInitializationException: Session 已關閉，無法載入！
```

**解決方案**：

```java
// 方案 1：在 Service 方法內存取
@Transactional
public NotebookDTO getNotebookWithNotes(Integer id) {
    Notebook notebook = notebookRepository.findById(id).get();
    List<Note> notes = notebook.getNotes();  // ✅ Session 還開著
    return new NotebookDTO(notebook, notes);
}

// 方案 2：使用 JOIN FETCH
@Query("SELECT n FROM Notebook n JOIN FETCH n.notes WHERE n.id = :id")
Notebook findByIdWithNotes(@Param("id") Integer id);

// 方案 3：Open Session In View（不推薦用於生產環境）
spring:
  jpa:
    open-in-view: true  # Session 保持到 View 層
```

#### 急切載入（Eager Loading）

```java
@Entity
public class Note {
    @ManyToOne(fetch = FetchType.EAGER)  // 急切載入（預設）
    private User creator;
}

// 查詢 Note 時，自動載入 creator
Note note = noteRepository.findById(1).get();
// 執行：
// SELECT * FROM note WHERE id = 1
// SELECT * FROM user WHERE id = note.creator_id  -- 自動執行
```

**預設的 Fetch 策略**：

| 關聯類型 | 預設策略 | 原因 |
|---------|---------|------|
| `@ManyToOne` | EAGER | 通常需要父實體資訊 |
| `@OneToOne` | EAGER | 一對一關係緊密 |
| `@OneToMany` | LAZY | 集合可能很大 |
| `@ManyToMany` | LAZY | 集合可能很大 |

**建議**：
- ✅ 預設使用 LAZY（避免不必要的查詢）
- ✅ 需要時使用 JOIN FETCH 或 EntityGraph
- ❌ 避免濫用 EAGER（可能造成效能問題）

```java
// ❌ 不好：所有關聯都用 EAGER
@Entity
public class Notebook {
    @OneToMany(fetch = FetchType.EAGER)
    private List<Note> notes;  // 可能有 1000+ 筆

    @OneToMany(fetch = FetchType.EAGER)
    private List<Subscription> subscriptions;  // 又載入更多
}
// 結果：查詢 1 個 Notebook，可能載入數千筆資料！

// ✅ 好：預設 LAZY，按需載入
@Entity
public class Notebook {
    @OneToMany(fetch = FetchType.LAZY)
    private List<Note> notes;

    @OneToMany(fetch = FetchType.LAZY)
    private List<Subscription> subscriptions;
}

// 使用時明確指定要載入什麼
@Query("SELECT n FROM Notebook n JOIN FETCH n.notes WHERE n.id = :id")
Notebook findByIdWithNotes(@Param("id") Integer id);
```

### 批次操作

#### 為什麼需要批次操作？

**不好的做法**：
```java
// 逐個儲存 - 產生 1000 個 INSERT 語句
List<Note> notes = createManyNotes(1000);
for (Note note : notes) {
    noteRepository.save(note);  // 每次都訪問資料庫
}
// 執行時間：假設每次 10ms，總共 10 秒
```

**好的做法**：
```java
// 批次儲存 - Hibernate 會優化為批次 INSERT
List<Note> notes = createManyNotes(1000);
noteRepository.saveAll(notes);
// 執行時間：可能只需要 1-2 秒
```

#### 配置批次大小

```yaml
# application.yml
spring:
  jpa:
    properties:
      hibernate:
        jdbc:
          batch_size: 20  # 每批次 20 筆
        order_inserts: true  # 排序 INSERT 語句
        order_updates: true  # 排序 UPDATE 語句
```

**實際執行的 SQL**：
```sql
-- 不使用批次（1000 個語句）
INSERT INTO note (title, details) VALUES ('Note 1', 'Details 1');
INSERT INTO note (title, details) VALUES ('Note 2', 'Details 2');
... 998 more ...

-- 使用批次（50 個語句，每次 20 筆）
INSERT INTO note (title, details) VALUES
  ('Note 1', 'Details 1'),
  ('Note 2', 'Details 2'),
  ...
  ('Note 20', 'Details 20');
-- 重複 50 次
```

#### 批次操作的最佳實踐

```java
@Service
public class BulkNoteService {

    @Autowired private EntityManager entityManager;

    @Transactional
    public void saveManyNotes(List<Note> notes) {
        int batchSize = 20;

        for (int i = 0; i < notes.size(); i++) {
            entityManager.persist(notes.get(i));

            // 每 20 筆執行一次
            if (i > 0 && i % batchSize == 0) {
                entityManager.flush();    // 執行 SQL
                entityManager.clear();    // 清空一級快取
            }
        }

        entityManager.flush();  // 處理剩餘的
        entityManager.clear();
    }
}
```

## 3.7 實際範例：完整的資料層設計

讓我們看一個完整的資料層設計流程：

### 1. 設計實體

```java
@Entity
@Table(name = "note")
public class Note extends EntityIdentifiedByIdOnly {

    @Column(name = "topic_constructor", length = 150)
    private String title;

    @Column(name = "details", columnDefinition = "TEXT")
    private String details;

    @ManyToOne
    @JoinColumn(name = "notebook_id")
    private Notebook notebook;

    @ManyToOne
    @JoinColumn(name = "creator_id")
    private User creator;

    @OneToMany(mappedBy = "parent", cascade = CascadeType.DETACH)
    @OrderBy("siblingOrder")
    private List<Note> children = new ArrayList<>();

    @Column(name = "created_at")
    private Timestamp createdAt;

    @Column(name = "deleted_at")
    private Timestamp deletedAt;
}
```

### 2. 建立 Repository

```java
public interface NoteRepository extends CrudRepository<Note, Integer> {

    // 方法名稱查詢
    List<Note> findByCreator(User creator);

    // 自訂 JPQL
    @Query("SELECT n FROM Note n " +
           "WHERE n.title LIKE :pattern " +
           "AND n.deletedAt IS NULL " +
           "ORDER BY n.createdAt DESC")
    List<Note> searchNotes(@Param("pattern") String pattern);

    // 分頁查詢
    Page<Note> findByNotebook(Notebook notebook, Pageable pageable);
}
```

### 3. 建立 Flyway 遷移

```sql
-- V200000001__create_note_table.sql
CREATE TABLE note (
  id INT AUTO_INCREMENT PRIMARY KEY,
  topic_constructor VARCHAR(150) NOT NULL,
  details TEXT,
  notebook_id INT NOT NULL,
  creator_id INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  deleted_at TIMESTAMP NULL,
  
  INDEX idx_notebook (notebook_id),
  INDEX idx_creator (creator_id),
  INDEX idx_created_at (created_at),
  
  FOREIGN KEY (notebook_id) REFERENCES notebook(id),
  FOREIGN KEY (creator_id) REFERENCES user(id)
);
```

### 4. Service 層使用

```java
@Service
public class NoteService {
    private final NoteRepository noteRepository;

    public Note createNote(NoteCreationDTO dto, User creator) {
        Note note = new Note();
        note.setTitle(dto.getTitle());
        note.setCreator(creator);
        note.setCreatedAt(new Timestamp(System.currentTimeMillis()));
        
        return noteRepository.save(note);
    }

    public List<Note> searchNotes(String keyword) {
        return noteRepository.searchNotes("%" + keyword + "%");
    }

    public void deleteNote(Note note) {
        note.setDeletedAt(new Timestamp(System.currentTimeMillis()));
        noteRepository.save(note);
    }
}
```

## 下一步

現在你已經理解了資料持久化層的設計，接下來學習如何設計 RESTful API：

👉 [第四部分：REST API 設計](04-rest-api.md)

你將學習：
- REST API 設計原則
- 控制器的最佳實踐
- DTO 模式的應用
- 請求驗證和錯誤處理

---

**練習建議**：
1. 設計一個實體類別（例如：Book）
2. 建立對應的 Repository
3. 寫幾個自訂查詢方法
4. 建立 Flyway 遷移檔案
5. 測試 CRUD 操作
