# 第七部分：安全機制實作 🔒

## 7.1 Spring Security 配置

### 生產環境配置

```java
// 檔案：configs/ProductionConfiguration.java
@Configuration
@Profile("prod")
@EnableWebSecurity
@EnableMethodSecurity(prePostEnabled = true, securedEnabled = true)
public class ProductionConfiguration {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.csrf(AbstractHttpConfigurer::disable);  // 停用 CSRF
        
        http.authorizeHttpRequests(auth -> 
            auth.requestMatchers("/api/healthcheck").permitAll()
                .anyRequest().authenticated()
        );
        
        http.oauth2Login(Customizer.withDefaults());  // OAuth2 登入
        
        return http.build();
    }
}
```

### 測試環境配置

```java
@Configuration
@Profile({"test", "e2e"})
@EnableWebSecurity
public class NonProductConfiguration {
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
    
    @Bean
    public UserDetailsService userDetailsService(PasswordEncoder encoder) {
        InMemoryUserDetailsManager manager = new InMemoryUserDetailsManager();
        // 建立測試使用者
        return manager;
    }
}
```

## 7.2 認證機制

### OAuth2 認證（生產環境）

```yaml
# application.yml
spring:
  security:
    oauth2:
      client:
        registration:
          github:
            clientId: ${OAUTH2_github_client_id}
            clientSecret: ${OAUTH2_github_client_secret}
```

### Token 認證

```java
// 檔案：controllers/currentUser/CurrentUserFetcherFromRequest.java
@Component
@RequestScope
public class CurrentUserFetcherFromRequest implements CurrentUserFetcher {
    
    @Override
    public UserModel getUser() {
        // 檢查 Authorization header
        String authHeader = request.getHeader("Authorization");
        if (authHeader != null && authHeader.startsWith("Bearer ")) {
            String token = authHeader.substring(7);
            return getUserByToken(token);
        }
        
        // 從 OAuth2/Session 取得使用者
        return getUserFromPrincipal();
    }
}
```

## 7.3 授權模式

### 自訂授權檢查

```java
// 檔案：models/Authorization.java
public record Authorization(User user, ModelFactoryService modelFactoryService) {
    
    public <T> void assertAuthorization(T object) 
            throws UnexpectedNoAccessRightException {
        switch (object) {
            case Note note -> assertAuthorizationNote(note);
            case Notebook notebook -> assertAuthorizationNotebook(notebook);
            case Circle circle -> assertAuthorizationCircle(circle);
            default -> throw new IllegalArgumentException();
        }
    }
    
    private void assertAuthorizationNote(Note note) 
            throws UnexpectedNoAccessRightException {
        assertLoggedIn();
        if (!hasFullAuthority(note.getNotebook())) {
            throw new UnexpectedNoAccessRightException();
        }
    }
}
```

### 在 Controller 中使用

```java
@RestController
public class NoteController {
    private final UserModel currentUser;
    
    @PostMapping("/{note}/delete")
    public void deleteNote(@PathVariable Note note) 
            throws UnexpectedNoAccessRightException {
        currentUser.assertAuthorization(note);  // 權限檢查
        noteService.delete(note);
    }
}
```

## 7.4 輸入驗證

### Bean Validation

```java
public class NoteCreationDTO {
    @NotNull
    @Size(min = 1, max = 150)
    private String newTitle;
    
    @Pattern(regexp = "^$|Q\\d+")
    private String wikidataId;
}
```

### 自訂驗證器

```java
@ValidateMultipartFile(
    maxSize = 20 * 1024 * 1024,
    allowedTypes = {"audio/mpeg", "audio/wav"}
)
private MultipartFile uploadAudioFile;
```

## 7.5 安全最佳實踐

### ✅ 已實作

- SQL Injection 防護（使用 JPA 參數化查詢）
- 密碼加密（BCrypt）
- OAuth2 認證
- 資源級授權
- 檔案上傳驗證

### ⚠️ 需要注意

- CSRF 已停用（適用於 API）
- 需要在前端實作 CORS
- 建議實作 Rate Limiting

## 下一步

👉 [第八部分：異常處理與錯誤管理](08-error-handling.md)

學習如何優雅地處理錯誤。
