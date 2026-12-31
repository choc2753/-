# 江旻騏的小屋

使用 HTML、CSS、JavaScript 與 Bootstrap 5 製作的個人作品集網站。包含首頁照片輪播、精選作品、關於我與聯絡資訊。

## 專案結構

```text
index.html              網站首頁與內容
assets/site.css         網站樣式
assets/site.js          輪播、導覽與作品介紹互動
assets/vendor/          本機存放的 Bootstrap 檔案
tools/                  本機預覽及造型圖產生工具
.nojekyll               讓 GitHub Pages 直接發布靜態檔案
.gitignore              排除不需要提交的本機檔案
```

## 本機預覽

直接開啟 `index.html`，或安裝 Node.js 後在專案目錄執行以下指令，再開啟 `http://127.0.0.1:4173`。

```powershell
node tools/serve.mjs
```

## 上傳到 GitHub

先在 GitHub 建立空的儲存庫。將下方的 `USERNAME` 和 `REPOSITORY` 換成你的 GitHub 帳號與儲存庫名稱，再於專案目錄執行。

```powershell
git add .
git commit -m "建立個人作品集網站"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

若已設定 `origin`，可先用 `git remote -v` 確認遠端網址，無須重複新增。

## 使用 GitHub Pages 上架

1. 開啟 GitHub 儲存庫的 **Settings → Pages**。
2. 在 **Build and deployment** 的 **Source** 選擇 **Deploy from a branch**。
3. 選擇 `main` 和 `/ (root)`，按 **Save**。
4. 等待發布完成，Pages 頁面會顯示網站網址。一般專案網址為 `https://USERNAME.github.io/REPOSITORY/`。

之後修改網站時，提交並推送到 `main` 即可更新。官方說明請參考 [GitHub Pages 快速入門](https://docs.github.com/en/pages/quickstart)。

## 修改內容

- 在 `index.html` 修改標題、介紹、聯絡資訊與輪播圖片的 `src` 和 `alt`。
- 在 `assets/site.css` 修改色彩、字體與響應式版面。
- 在 `assets/site.js` 修改輪播間隔與作品介紹。

目前輪播使用外部圖片網址，顯示時需要網路連線。也可以將有使用權的照片放進 `assets`，並將 `src` 改為相對路徑。上架前請確認圖片使用權，並確認公開的聯絡資訊符合你的意願。
