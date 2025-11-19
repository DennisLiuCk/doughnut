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

## 3.5 JPA 進階功能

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

**問題**：
```java
// 查詢所有 Notebook
List<Notebook> notebooks = notebookRepository.findAll();

// 對每個 Notebook 查詢其 Notes - 產生 N 個額外查詢！
for (Notebook notebook : notebooks) {
    List<Note> notes = notebook.getNotes();  // 每次都查詢資料庫
}
```

**解決方案 1：JOIN FETCH**
```java
@Query("SELECT n FROM Notebook n JOIN FETCH n.notes")
List<Notebook> findAllWithNotes();
```

**解決方案 2：EntityGraph**
```java
@EntityGraph(attributePaths = {"notes"})
List<Notebook> findAll();
```

### 延遲載入 vs 急切載入

```java
// 延遲載入（預設for @OneToMany, @ManyToMany）
@OneToMany(fetch = FetchType.LAZY)
private List<Note> notes;  // 訪問時才查詢

// 急切載入（預設 for @ManyToOne, @OneToOne）
@ManyToOne(fetch = FetchType.EAGER)
private User creator;  // 立即查詢
```

**建議**：
- 預設使用 LAZY
- 需要時使用 JOIN FETCH 或 EntityGraph

### 批次操作

```java
// 批次插入
List<Note> notes = createManyNotes();
noteRepository.saveAll(notes);  // 比逐個 save() 更有效率

// 配置批次大小
spring:
  jpa:
    properties:
      hibernate:
        jdbc.batch_size: 20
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
