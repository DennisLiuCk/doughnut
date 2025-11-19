# Java 後端專案深度學習指南

## 📖 關於本學習指南

本指南基於 Doughnut Backend 專案的深度分析，為 Java 後端初學者提供全面、系統化的學習資料。

## 🎯 學習目標

- 理解現代 Java 後端專案的結構和組織方式
- 掌握 Spring Boot 框架的核心概念和最佳實踐
- 學習企業級應用的設計模式和架構模式
- 了解完整的測試策略和方法
- 熟悉安全機制和異常處理的實作方式

## 📚 章節目錄

### [第一部分：專案概覽與架構](01-project-overview.md)
- 專案基本資訊
- 專案結構詳解
- 分層架構模式
- 技術棧介紹

### [第二部分：Spring Boot 框架應用](02-spring-boot.md)
- Spring Boot 核心概念
- 依賴注入（Dependency Injection）
- Spring 註解詳解
- 配置管理
- Spring Boot Starters

### [第三部分：資料持久化層設計](03-data-persistence.md)
- JPA 與 Hibernate 基礎
- 實體類（Entity）設計
- 實體關係映射
- Repository 模式
- 資料庫遷移（Flyway）

### [第四部分：REST API 設計](04-rest-api.md)
- RESTful API 基礎
- 控制器設計模式
- DTO 模式
- 請求驗證
- 異常處理與錯誤回應

### [第五部分：測試策略與實踐](05-testing.md)
- 測試框架介紹
- 測試資料建構器模式
- 整合測試
- 單元測試
- 參數化測試
- 斷言模式

### [第六部分：設計模式應用](06-design-patterns.md)
- 工廠模式（Factory Pattern）
- 建造者模式（Builder Pattern）
- 策略模式（Strategy Pattern）
- 倉儲模式（Repository Pattern）
- 裝飾者模式（Decorator Pattern）
- SOLID 原則實踐

### [第七部分：安全機制實作](07-security.md)
- Spring Security 配置
- 認證機制（OAuth2、Token）
- 授權模式
- 存取控制
- 輸入驗證與消毒
- 安全最佳實踐

### [第八部分：異常處理與錯誤管理](08-error-handling.md)
- 自訂異常階層
- 全域異常處理器
- 錯誤回應模式
- 日誌記錄策略
- 錯誤復原機制

## 🚀 如何使用本指南

### 建議學習路徑

**初學者路徑**（從基礎開始）：
1. 第一部分 → 第二部分 → 第三部分 → 第四部分 → 第五部分

**進階路徑**（有 Java 基礎）：
1. 第一部分（快速瀏覽）→ 第六部分 → 第七部分 → 第八部分

**實踐導向路徑**：
1. 第一部分 → 第四部分 → 第五部分 → 第三部分 → 第二部分

### 學習建議

1. **動手實踐**
   - 跟著範例程式碼自己實作
   - 修改參數觀察執行結果
   - 嘗試新增功能

2. **結合專案**
   - 對照本地專案程式碼
   - 使用 IDE 追蹤程式碼執行流程
   - 執行測試並觀察結果

3. **做筆記**
   - 記錄不理解的概念
   - 整理自己的理解
   - 建立知識關聯圖

4. **循序漸進**
   - 不要急於求成
   - 每個概念都要確實理解
   - 遇到困難可以回頭複習前面章節

## 📊 專案統計資訊

- **Java 檔案數量**：322 個主程式 + 131 個測試
- **程式碼行數**：約 30,000+ 行
- **Spring Boot 版本**：3.4.11
- **Java 版本**：24
- **資料庫遷移**：118 個 Flyway 遷移檔案
- **API 端點**：80+ 個控制器

## 📋 學習前置知識

### 必備知識

在開始學習本指南之前，建議您具備以下基礎知識：

1. **Java 基礎** ⭐⭐⭐ (必須)
   - 物件導向程式設計 (OOP)
   - 類別、介面、繼承
   - 泛型 (Generics)
   - 集合框架 (Collections)
   - Lambda 表達式
   - Stream API

2. **HTTP 協定基礎** ⭐⭐ (重要)
   - GET、POST、PUT、DELETE 方法
   - 狀態碼 (200, 404, 500 等)
   - Header 和 Body
   - Cookie 和 Session

3. **資料庫基礎** ⭐⭐ (重要)
   - SQL 查詢語法 (SELECT, INSERT, UPDATE, DELETE)
   - 資料表關聯 (JOIN)
   - 主鍵和外鍵概念

4. **Git 版本控制** ⭐ (建議)
   - 基本 Git 操作
   - 分支和合併概念

### 建議具備（但非必須）

- Maven 或 Gradle 建構工具基礎
- JSON 格式理解
- RESTful API 概念
- Linux 基本指令

### 學習時間估算

根據不同背景，預估學習時間：

| 背景 | 預估時間 | 建議學習方式 |
|------|---------|------------|
| Java 初學者 | 4-6 週 | 跟著範例逐步實作，每章至少練習 2-3 次 |
| 有 Java 基礎 | 2-3 週 | 重點學習 Spring Boot 和設計模式章節 |
| 有 Web 開發經驗 | 1-2 週 | 快速瀏覽基礎，深入研究進階主題 |
| 資深開發者 | 3-5 天 | 作為參考手冊，學習特定技術實作 |

## 🛠️ 環境設置指南

### 必要軟體安裝

1. **Java Development Kit (JDK)**
   ```bash
   # 檢查版本（需要 Java 17 或以上）
   java -version

   # 推薦使用 SDKMAN 管理 Java 版本
   curl -s "https://get.sdkman.io" | bash
   sdk install java 24-open
   ```

2. **Gradle 或 Maven**
   ```bash
   # 專案使用 Gradle
   gradle -version

   # 或使用專案內建的 Gradle Wrapper
   ./gradlew -version
   ```

3. **MySQL**
   ```bash
   # 安裝 MySQL（推薦使用 Docker）
   docker run -d \
     --name mysql-doughnut \
     -e MYSQL_ROOT_PASSWORD=root \
     -e MYSQL_DATABASE=doughnut_test \
     -p 3306:3306 \
     mysql:9.4.0
   ```

4. **IDE 選擇**
   - **IntelliJ IDEA** (強烈推薦)
     - Ultimate 版本有完整的 Spring Boot 支援
     - Community 版本也可使用，但功能較少
   - **Visual Studio Code**
     - 需安裝 Java Extension Pack
     - Spring Boot Extension Pack
   - **Eclipse**
     - 需安裝 Spring Tools 4

### 專案執行步驟

```bash
# 1. Clone 專案
git clone https://github.com/your-repo/doughnut.git
cd doughnut/backend

# 2. 配置資料庫連線（編輯 application.yml）
# 或設定環境變數
export DB_URL=jdbc:mysql://localhost:3306/doughnut_test
export DB_USER=root
export DB_PASSWORD=root

# 3. 執行資料庫遷移
./gradlew migrateTestDB -Dspring.profiles.active=test

# 4. 執行測試
./gradlew test

# 5. 啟動應用程式
./gradlew bootRun

# 6. 存取應用程式
# http://localhost:8081
```

### 開發環境優化

**IntelliJ IDEA 設定建議**：
1. 啟用 Lombok 外掛程式
2. 設定 Code Style 為 Google Java Style
3. 啟用自動 import 優化
4. 配置 Spring Boot Run Configuration

**VS Code 設定建議**：
```json
{
  "java.configuration.updateBuildConfiguration": "automatic",
  "java.compile.nullAnalysis.mode": "automatic",
  "spring-boot.ls.java.home": "/path/to/java/24"
}
```

## ❓ 常見問題 FAQ

### Q1: 我是完全的 Java 初學者，可以直接學習這個專案嗎？

**A**: 不建議。本指南假設您已具備 Java 基礎知識。建議先學習：
- Java 基礎語法（1-2 週）
- 物件導向概念（1 週）
- 集合框架和泛型（1 週）
- 然後再開始本課程

推薦資源：
- [Oracle Java Tutorials](https://docs.oracle.com/javase/tutorial/)
- [Java 程式設計入門](https://openhome.cc/Gossip/Java/)

### Q2: 為什麼專案使用這麼新的 Java 24 版本？實際工作是否適用？

**A**:
- **學習目的**：展示最新的 Java 特性（Record、Pattern Matching、Switch 表達式）
- **實際工作**：目前企業多使用 Java 11 或 Java 17 (LTS 版本)
- **遷移**：本專案的程式碼可以相容 Java 17，只需調整少數語法

### Q3: 我不會前端，可以只學習後端部分嗎？

**A**: 可以！本指南專注於後端開發：
- 所有範例都是後端 API
- 可以使用 Postman 或 curl 測試 API
- 不需要前端知識即可學習

### Q4: Spring Boot 和 Spring Framework 有什麼差別？

**A**:
- **Spring Framework**：完整的企業級框架，需要大量配置
- **Spring Boot**：基於 Spring Framework，提供：
  - 自動配置
  - 內嵌伺服器
  - 快速開發體驗
- **關係**：Spring Boot = Spring Framework + 自動配置 + 約定優於配置

### Q5: 學完這個指南後，我能獨立開發專案嗎？

**A**: 能掌握 80% 的企業級後端開發技能：
- ✅ 能設計和實作 RESTful API
- ✅ 能處理資料庫操作
- ✅ 能撰寫測試
- ✅ 能應用設計模式
- ⚠️ 需額外學習：部署、效能優化、微服務架構

### Q6: 測試真的那麼重要嗎？可以跳過嗎？

**A**: **不建議跳過**。原因：
- 測試是專業開發的基本要求
- 重構時需要測試保證功能正確
- 面試時會被問到測試知識
- 本專案 60% 是整合測試，展示最佳實踐

### Q7: 如果遇到錯誤或不理解的地方怎麼辦？

**A**: 建議步驟：
1. 仔細閱讀錯誤訊息
2. 查看文檔中的相關章節
3. 使用 IDE 的除錯功能
4. 搜尋 Stack Overflow
5. 查閱 Spring Boot 官方文檔
6. 在專案 Issues 提問

## 📚 推薦學習資源

### 官方文檔

1. **Spring Boot 官方文檔** ⭐⭐⭐
   - [Spring Boot Reference](https://docs.spring.io/spring-boot/docs/current/reference/html/)
   - 最權威的資料來源

2. **Spring Framework 文檔**
   - [Spring Framework Documentation](https://docs.spring.io/spring-framework/docs/current/reference/html/)

3. **JPA 規範**
   - [Jakarta Persistence](https://jakarta.ee/specifications/persistence/)

### 線上課程

1. **Spring Boot 基礎**
   - [Spring Boot Tutorial - 保哥](https://www.youtube.com/user/DoggyP00)（繁體中文）
   - [Spring Boot Full Course - Amigoscode](https://www.youtube.com/c/amigoscode)（英文）

2. **測試驅動開發**
   - [Test Driven Development - 91 哥](https://www.youtube.com/c/91agile)（繁體中文）

### 推薦書籍

1. **Spring in Action (第 6 版)**
   - 適合：初學者到中級
   - 內容：Spring Boot 完整介紹

2. **Effective Java (第 3 版)**
   - 作者：Joshua Bloch
   - 內容：Java 最佳實踐

3. **Clean Code**
   - 作者：Robert C. Martin
   - 內容：程式碼品質和設計原則

### 實用工具

1. **線上 API 測試**
   - [Postman](https://www.postman.com/)
   - [Insomnia](https://insomnia.rest/)

2. **資料庫工具**
   - [DBeaver](https://dbeaver.io/) - 通用資料庫工具
   - [MySQL Workbench](https://www.mysql.com/products/workbench/) - MySQL 專用

3. **Git 學習**
   - [Learn Git Branching](https://learngitbranching.js.org/) - 互動式教學
   - [Git 教學 - 高見龍](https://gitbook.tw/) - 繁體中文教學

### 社群資源

1. **Stack Overflow**
   - 標籤：`spring-boot`, `jpa`, `spring-data-jpa`

2. **GitHub**
   - 搜尋相關專案學習實際案例

3. **Reddit**
   - r/java
   - r/SpringBoot

## 💭 學習心態建議

### 不要被嚇到

- 看到 30,000 行程式碼很正常會覺得壓力大
- **記住**：沒有人要求你一次全部看完
- 專注於理解概念，而非記憶程式碼

### 循序漸進

```
第一次閱讀：理解整體架構
    ↓
第二次閱讀：深入關鍵章節，實際操作
    ↓
第三次閱讀：思考為什麼這樣設計
    ↓
實際應用：建立自己的專案
```

### 主動學習

- ✅ 修改範例程式碼，觀察結果
- ✅ 嘗試實作類似功能
- ✅ 解釋概念給其他人聽
- ❌ 只是被動閱讀

### 建立學習筆記

建議使用：
- Notion / Obsidian 做筆記
- 畫架構圖加深理解
- 記錄遇到的問題和解決方法

## 🔍 關鍵特色

本專案展現了以下企業級開發最佳實踐：

✅ **清晰的分層架構** - 展示專業的程式碼組織方式
✅ **完整的測試覆蓋** - 包含單元測試和整合測試
✅ **豐富的設計模式** - 實際應用多種經典設計模式
✅ **現代化技術棧** - 使用最新版本的 Spring Boot 和 Java
✅ **完善的錯誤處理** - 全域異常處理和自訂錯誤回應
✅ **安全機制完整** - OAuth2 認證和細粒度授權
✅ **資料庫版本控制** - 使用 Flyway 管理 schema 變更
✅ **AI 整合** - 展示如何整合現代 AI 服務

## 💡 學習心得分享

在學習過程中，您可能會發現：

1. **Spring 的魔法背後**
   - 理解依賴注入和控制反轉的威力
   - 註解如何簡化配置
   - 自動配置如何運作

2. **測試的重要性**
   - 測試不只是驗證功能
   - 好的測試促進好的設計
   - 測試資料建構器大幅提升效率

3. **設計模式的實用性**
   - 設計模式不是為了炫技
   - 每個模式都解決特定問題
   - 在實際專案中的應用

4. **架構設計的考量**
   - 為什麼要分層
   - 如何平衡複雜度和靈活性
   - 企業級應用的權衡

## 🤝 貢獻

如果您在學習過程中發現任何錯誤或有改進建議，歡迎提出！

## 📝 版本資訊

- **建立日期**：2025-11-19
- **分析版本**：基於 commit `eb4b4f4`
- **文件版本**：v1.0

---

開始您的 Java 後端學習之旅吧！🚀
