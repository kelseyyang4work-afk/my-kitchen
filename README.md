# 🥬 我的菜籃 My Kitchen

**讓每一次買菜、每一頓飯，都知道自己花了多少錢。**

My Kitchen is a lightweight, privacy-first grocery expense and meal cost management web app designed for everyday home cooking.

我的菜籃是一款專為家庭日常採買與自煮生活設計的食材記帳工具，整合採買支出、食材庫存、每餐成本及基礎食譜推薦，讓家庭伙食費管理變得更簡單。

## 🚀 開始使用

[立即使用 My Kitchen](https://kelseyyang4work-afk.github.io/my-kitchen/)

- 免費使用，無須註冊帳號
- 支援手機及電腦瀏覽器
- 可加入 iPhone 或 Android 手機主畫面
- 無須購買 AI API

## 💡 開發理念

一般記帳工具可以告訴我們買菜花了多少錢，卻不一定能回答：

- 自己煮一餐到底要花多少錢？
- 好市多一次買的大包裝食材，可以吃幾餐？
- 家中還剩下多少食材？
- 哪個採買通路占了最多伙食支出？

My Kitchen 希望透過簡單直覺的操作，讓使用者更了解自己的家庭飲食成本，減少食材浪費，建立可持續的採買習慣。

## ✨ 核心功能

### 採買記帳 Grocery Tracking

- 支援好市多、全聯、菜市場及自訂採買通路
- 食材分類與常用食材管理
- 自動記憶新增的食材
- 食材重量及容量選填
- 好市多收據 OCR 辨識與批次入帳

### 食材庫存 Inventory Management

- 自動建立採買批次
- 追蹤食材剩餘比例
- 計算剩餘庫存價值
- 支援後續補充食材重量

### 每餐成本 Meal Cost Tracking

- 依食材使用比例計算成本，無須每次秤重
- 支援自訂食材使用百分比
- 計算整餐成本及平均每人成本
- 儲存常用餐點
- 自動扣除使用的食材庫存

### 支出分析 Expense Analytics

- 每月採買支出
- 每月食材消耗成本
- 平均每餐及每人成本
- 採買通路支出分析
- 近六個月支出趨勢

### 食譜推薦 Recipe Suggestions

- 依現有庫存配對內建食譜
- 基礎食材熱量估算
- 預估料理成本

## 📱 手機安裝方式

iOS：

1. 使用 Safari 開啟 My Kitchen。
2. 點選分享按鈕。
3. 選擇加入主畫面。

Android：

1. 使用 Chrome 開啟 My Kitchen。
2. 點選瀏覽器選單。
3. 選擇加入主畫面或安裝網頁應用程式（依瀏覽器支援情況）。

## 🔒 資料與隱私

目前採用 LocalStorage 保存記帳資料，不需要建立帳號，也沒有集中式使用者資料庫。

- 記帳及庫存資料儲存在使用者的瀏覽器。
- 不同使用者的記帳資料不會自動共享。
- 支援資料匯出及匯入備份。
- 收據 OCR 在瀏覽器端處理，辨識模型及相關資源需要透過網路載入。
- 清除瀏覽器資料或更換裝置可能造成資料遺失，請定期備份。

## 🛠 Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Tesseract.js
- Browser LocalStorage
- Web App Manifest
- GitHub Pages

## 🗺 Product Roadmap

Potential future improvements:

- [ ] 商品編號與包裝重量記憶
- [ ] 食材歷史價格比較
- [ ] 每月伙食預算
- [ ] 智慧購物清單
- [ ] 跨裝置雲端備份
- [ ] 家庭共享帳本
- [ ] 原生 iOS App
- [ ] 多語言支援

## ⚠️ 使用說明

本專案目前為早期 Beta 版本。

收據辨識結果、食材份量、熱量及餐食成本均可能存在估算誤差，請依實際情況核對。

目前尚未提供跨裝置自動同步，也未保證所有手機與瀏覽器的完整相容性。

## 💬 Feedback & Contributions

歡迎透過 GitHub Issues 提供功能建議、使用心得及問題回報。

## 📄 License

Source code is publicly available for review. Formal licensing terms are pending.

## 👩‍💻 Creator

Created by Kelsey Yang.

Built from a real-life need to simplify grocery expenses and everyday home cooking.

**Spend smarter. Cook better. Waste less.**
