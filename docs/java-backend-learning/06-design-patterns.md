# 第六部分：設計模式應用 🎨

## 6.1 工廠模式（Factory Pattern）

### ModelFactoryService - 中央工廠

```java
// 檔案：factoryServices/ModelFactoryService.java
@Service
public class ModelFactoryService {
    @Autowired public NoteRepository noteRepository;
    @Autowired public UserRepository userRepository;
    // ... 更多 Repository

    // 工廠方法
    public UserModel toUserModel(User user) {
        return new UserModel(user, this);
    }

    public Note createLink(Note source, Note target, User creator, LinkType type) {
        Note link = buildALink(source, target, creator, type);
        save(link);
        return link;
    }
}
```

**優點**：
- 集中管理物件建立邏輯
- 隱藏建立細節
- 容易維護和擴充

## 6.2 建造者模式（Builder Pattern）

### Lombok @Builder

```java
@Entity
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ConversationMessage {
    private String message;
    
    @Builder.Default
    private Boolean readByReceiver = false;
}

// 使用
ConversationMessage msg = ConversationMessage.builder()
    .message("Hello")
    .readByReceiver(false)
    .build();
```

### 自訂 Builder

```java
// 檔案：models/ImageBuilder.java
public class ImageBuilder {
    public Image buildImageFromUploadedImage(User user, MultipartFile file) 
            throws IOException {
        Image image = new Image();
        image.setUser(user);
        image.setName(file.getOriginalFilename());
        AttachmentBlob blob = getImageBlob(file);
        image.setBlob(blob);
        return image;
    }
}
```

## 6.3 策略模式（Strategy Pattern）

### Randomizer 策略

```java
// 介面
public interface Randomizer {
    <T> List<T> shuffle(List<T> list);
    <T> Optional<T> chooseOneRandomly(List<T> list);
}

// 實作 1：真實隨機
public class RealRandomizer implements Randomizer {
    Random rand = new Random();
    
    @Override
    public <T> List<T> shuffle(List<T> list) {
        List<T> newList = new ArrayList<>(list);
        Collections.shuffle(newList, rand);
        return newList;
    }
}

// 實作 2：確定性（測試用）
public class NonRandomizer implements Randomizer {
    @Override
    public <T> List<T> shuffle(List<T> list) {
        return new ArrayList<>(list);  // 不打亂
    }
}
```

**使用場景**：
- 生產環境：RealRandomizer
- 測試環境：NonRandomizer（結果可預測）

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
