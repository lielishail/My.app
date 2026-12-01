# DAILY'S BECOMES BETTER — Android APK (Capacitor)

個人用每日追蹤 App，使用 Capacitor 包裝成 Android APK。

## 使用方式（GitHub Actions 自動打包）

1. 建立一個新的 GitHub 倉庫（建議 public）
2. 把這個資料夾內的所有檔案上傳到倉庫根目錄（保持結構）
3. 到倉庫的 **Actions** 頁面
4. 選擇 **Build APK** → **Run workflow**
5. 等待約 3–6 分鐘
6. 完成後在 Artifacts 下載 `DailyBetter-APK`
7. 解壓後把 `.apk` 傳到手機安裝（需允許「未知來源」）

## 檔案結構

```
.
├── www/
│   └── index.html          ← 你的完整 App
├── package.json
├── capacitor.config.json
├── .github/
│   └── workflows/
│       └── build-apk.yml
└── README.md
```

## 更新 App 內容

直接修改 `www/index.html`，然後 push 到 GitHub，或手動再跑一次 Actions 即可產生新 APK。

## 注意

- 這是 **Debug APK**，適合自己安裝使用。
- 資料存在手機 localStorage，與瀏覽器版本互不干擾。
- 包名：`com.elisha.dailybetter`
