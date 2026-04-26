# Hugo 部署到 Cloudflare Pages 研究報告

## 1. Cloudflare Pages 支援 Hugo 的官方方式

Cloudflare Pages 提供兩種部署 Hugo 網站的方式：

### 方式一：Git 整合（推薦，官方支援）

這是標準方式，透過 Cloudflare Dashboard 連接 GitHub/GitLab 倉庫，實現自動部署。

流程：
1. 前往 Workers & Pages → Create application → Pages 標籤
2. 選擇 "Import an existing Git repository"
3. 連接 GitHub 倉庫，選擇要部署的分支（通常為 `main`）
4. Framework preset 選擇 Hugo，系統會自動帶入 build command 和 output directory

官方文件：https://developers.cloudflare.com/pages/framework-guides/deploy-a-hugo-site/

### 方式二：Cloudflare Workers + Wrangler

Hugo 官方文件提供另一種方式，透過 `wrangler.toml` 和自訂 build script 部署到 Cloudflare Workers。

適用場景：需要更精細控制建置流程，或需要與 Workers 功能整合。

文件：https://gohugo.io/host-and-deploy/host-on-cloudflare/

---

## 2. Build Command 和 Output 目錄

### Framework Preset 自動設定

當在 Cloudflare Dashboard 選擇 Hugo 作為 Framework Preset 時：

| 設定項目 | 值 |
|---------|-----|
| Build command | `hugo` |
| Build output directory | `public` |

### 自訂 Hugo 版本

Hugo 預設使用舊版本，需手動指定：

1. 前往 Pages 專案 → Settings → Environment variables
2. 新增環境變數：`HUGO_VERSION` = 想要的版本（如 `0.128.0`）

### Build Command 變化

基本的 `hugo` 命令已足夠，但可依需求調整：

```bash
# 基本靜態生成
hugo

# 加上垃圾回收和 minify（官方 Hugo on Cloudflare 文件建議）
hugo --gc --minify

# 配合 Cloudflare 提供的 base URL 環境變數
hugo --baseURL $CF_PAGES_URL
```

> 重要：若使用自訂網域，`CF_PAGES_URL` 環境變數會自動設為 `https://<YOUR_SITE>.pages.dev`，可用於 Hugo 的 baseURL 設定，確保網站內的所有連結正確。

### Output 目錄

預設為 `public`，可在 `hugo.toml` 中透過 `publishDir` 設定修改。

---

## 3. 環境變數設定

### Cloudflare 內建環境變數（自動注入）

| 環境變數 | 說明 |
|---------|------|
| `CI` | 設為 `true`，用於辨識 CI 環境 |
| `CF_PAGES` | 設為 `1`，表示在 Cloudflare Pages 環境執行 |
| `CF_PAGES_COMMIT_SHA` | 目前 commit 的 SHA1 hash |
| `CF_PAGES_BRANCH` | 目前部署的分支名稱 |
| `CF_PAGES_URL` | 目前部署的 URL（格式：`https://<SITE>.pages.dev`） |

### 需要手動設定的環境變數

| 環境變數 | 用途 | 範例值 |
|---------|------|-------|
| `HUGO_VERSION` | 指定 Hugo 版本 | `0.128.0` |
| `HUGO_DART_SASS` | 啟用嵌入式 Dart Sass | `true` |
| `GO_VERSION` | 指定 Go 版本（如需自訂） | `1.26.1` |

### 設定方式

在 Cloudflare Dashboard：Workers & Pages → 選擇專案 → Settings → Environment variables

---

## 4. 已知的坑與限制

### 建置相關

- **Hugo 版本過舊**：Cloudflare Pages 預設使用的 Hugo 版本較舊，幾乎每次都需要手動設定 `HUGO_VERSION` 環境變數。
- **Incremental builds 不支援**：無法只建置變更的內容，每次都是完整建置。
- **Forked repositories**：fork 出來的 repository 的 commit/PR 不會觸發 preview deployments。

### 自訂網域相關

- **`*.pages.dev` 子網域無法變更**：若要更換，只能刪除專案重建。
- **無法使用萬用網域**（如 `*.example.com`）。
- **無法與 Cloudflare Access policy 衝突的網域一起使用**。
- **無法使用 Advanced Certificates**：因 Cloudflare for SaaS 憑證優先順序問題。
- **CAA 記錄限制**：若 DNS 有設定 CAA 記錄，需允許 letsencrypt 和其他常見 CA。

### 專案管理相關

- **無法從 Git 整合改為 Direct Upload**：第一次設定後就不能更換部署方式，如需更換只能刪除專案重建。
- **100+ 部署的專案**：可能無法透過 Dashboard 刪除，需使用 Wrangler CLI：
  ```bash
  npx wrangler pages deployment delete <DEPLOYMENT_ID> --project-name <PROJECT_NAME> --force
  ```

### 功能限制

- **Netlify Forms 不支援**：需使用 Pages Functions 作為替代方案。
- **`/functions` 目錄**：透過 Dashboard Direct Upload 時無法運作。
- **Pages Functions 不支援 Polyfills**。

---

## 5. 與 Vercel / Netlify 部署的比較

### 效能基準（2026 年 2 月）

| 平台 | Hugo 版本 | Dart Sass 支援 | 平均建置時間 | CDN 效能 |
|------|----------|---------------|------------|---------|
| **Cloudflare Pages** | 0.116.0（可自訂） | 是 | ~58 秒 | 高 |
| **Netlify** | 0.116.0（可自訂） | 是 | ~68 秒 | 中等 |
| **Vercel** | 0.92.0（固定） | 有限 | 63-117 秒 | 較慢 |

### 功能比較

| 功能 | Cloudflare Pages | Vercel | Netlify |
|------|-----------------|--------|---------|
| 自訂 Hugo 版本 | ✅ | ❌ | ✅ |
| Dart Sass 支援 | ✅ | ❌ | ✅ |
| 內建表單 | ❌ | ❌ | ✅ |
| 內建 Analytics | ❌ | ❌ | ✅ |
| Next.js 整合 | ❌ | ✅ | ❌ |
| Serverless Functions | Workers | 原生 | 原生 |
| 細部建置控制 | 豐富 | 有限 | 有限 |
| Git 整合 | ✅ | ✅ | ✅ |

### 何時選擇哪個平台

**選擇 Cloudflare Pages 當：**
- 需要自訂 Hugo 版本或 Dart Sass 支援
- 最大建置效能是關鍵考量
- 需要與 Cloudflare Workers 整合
- 企業級部署需要精細的建置控制

**選擇 Netlify 當：**
- 需要內建表單和 Analytics 功能
- 部署簡單的靜態網站
- 需要 CMS 整合（如 Netlify CMS）
- 小型企業、作品集、文件網站

**選擇 Vercel 當：**
- 使用 Next.js 或需要 SSR/ISR 功能
- 需要高速的冷啟動（serverless functions）
- 建置高流量動態應用程式

### Vercel 的已知限制

Vercel 無法指定 Hugo 版本（固定在 0.92.0），且在處理大量本地圖片（如使用 `imgh` shortcode）時效能顯著下降（117 秒 vs Cloudflare Pages 的 58 秒）。

---

## 6. 自訂網域和 CDN 加速設定

### 新增自訂網域

1. 在 Cloudflare Dashboard：Workers & Pages → 選擇專案 → Custom domains
2. 選擇 "Set up a domain"
3. 輸入想要的網域 → Continue

### DNS 設定要求

**子網域（如 `blog.example.com`）：**
- 在您的 DNS 提供者新增 CNAME 記錄：
  ```
  Type: CNAME
  Name: blog
  Content: <YOUR_SITE>.pages.dev
  ```

** apex 網域（如 `example.com`）：**
- 需將網域加入 Cloudflare 作為 zone
- 設定 nameserver 指向 Cloudflare
- 之後 Cloudflare 會自動建立必要的 DNS 記錄

### CDN 加速

Cloudflare Pages 預設就會使用 Cloudflare 全球 CDN（300+ edge locations）：

- 靜態資產自動快取
- 全球負載平衡
- DDoS 防護
- 自動 HTTPS

### 自訂網域的 SSL/TLS

- Cloudflare 會自動為自訂網域申請和更新 SSL 憑證
- 若有 CAA 記錄限制，需新增以下記錄允許 Cloudflare：
  ```
  example.com.  300  IN  CAA  0 issue "letsencrypt.org"
  example.com.  300  IN  CAA  0 issue "pki.goog; cansignhttpexchanges=yes"
  ```

### 移除自訂網域

需從兩處刪除：
1. **DNS Records**：前往 DNS Records 頁面找到 CNAME 記錄並刪除
2. **Pages 專案**：Workers & Pages → 選擇專案 → Custom domains → 選擇網域 → 刪除

### 停用 `*.pages.dev` 存取

可用兩種方式：
1. 使用 Cloudflare Access 保護 preview deployments
2. 使用 Bulk Redirect 將 `*.pages.dev` 流量重新導向自訂網域

---

## 快速參考

### 最簡部署設定

| 設定項目 | 值 |
|---------|-----|
| Framework preset | Hugo |
| Build command | `hugo` |
| Build directory | `public` |
| Hugo version | 設為最新穩定版（如 `0.128.0`） |

### 必要環境變數

```
HUGO_VERSION = 0.128.0（或最新穩定版）
```

### 自訂網域 DNS（子網域）

```
CNAME: blog.example.com → your-site.pages.dev
```

---

## 參考資源

- [Cloudflare Pages Hugo 官方文件](https://developers.cloudflare.com/pages/framework-guides/deploy-a-hugo-site/)
- [Hugo 官方 Cloudflare 部署指南](https://gohugo.io/host-and-deploy/host-on-cloudflare/)
- [Cloudflare Pages Build Configuration](https://developers.cloudflare.com/pages/configuration/build-configuration/)
- [Cloudflare Pages Custom Domains](https://developers.cloudflare.com/pages/configuration/custom-domains/)
- [Cloudflare Pages Known Issues](https://developers.cloudflare.com/pages/platform/known-issues/)
- [Hugo Deployment: Netlify, Vercel, and Cloudflare Pages Comparison](https://dasroot.net/posts/2026/01/hugo-deployment-netlify-vercel-cloudflare-pages-comparison/)
