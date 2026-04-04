---
title: 首頁
description: 歡迎加入
published: true
date: 2026-04-04T23:17:59.900Z
tags: index, home, 首頁
editor: markdown
dateCreated: 2026-04-04T22:32:04.105Z
---

---
title: 首頁-歡迎頁面
description: 歡迎頁面
published: true
date: 2026-04-03T16:28:00.880Z
tags: home, index, first, welcome
editor: markdown
dateCreated: 2026-04-03T14:15:33.035Z
---

# **🚀 歡迎使用 TeamChatUP**

感謝您選擇 **TeamChatUP**！這是一個專為高效能團隊通訊設計的後端服務，基於 Laravel 12、Octane (Swoole) 與 Reverb WebSocket 引擎打造。

## **🌟 核心特色**

-   **極速回應**：採用 Laravel Octane 驅動，預加載應用程式內容，消除 PHP 啟動開銷。
-   **即時通訊**：原生整合 Laravel Reverb，提供毫秒級的 WebSocket 訊息推送。
-   **管理便利**：內建 Filament 5 管理面板，輕鬆管理使用者、對話與 Webhooks。
-   **產品級部署**：完美適配 Zeabur 自動化部署，內建持久化儲存與 HTTPS 自動修正。
-   **郵件服務**：深度整合 Zeabur Email API，支援批次與定時發信。

## **🛠️ 快速入門**

如果您是第一次進入系統，可以嘗試以下步驟：

1.  **進入儀表板**：登入後訪問 `/dashboard` 即可看到目前的統計數據。
2.  **即時聊天**：在導覽列選擇「聊天室」，與您的團隊成員開始即時對話。
3.  **個人設定**：前往 `/settings/profile` 調整您的顯示名稱與頭像。
4.  **管理後台**：具備管理員權限的使用者可以進入 `/admin` 進行深度配置。

## **診斷指令**

我們內建了幾個專屬指令，協助您隨時掌握系統狀態：

-   **檢查連線報告**：

```plaintext
php artisan app:report
```

-   **診斷系統效能**：

```plaintext
php artisan test:perf
```

-   **測試 WebSocket 連線**：

```plaintext
php artisan test:ws
```

-   **發送測試郵件**：

```plaintext
php artisan test:email test@gmail.com
```

## **📄 授權說明**

本專案採用 [MIT License](https://file+.vscode-resource.vscode-cdn.net/Users/a123/PhpstormProjects/TeamChatUP-backend/LICENSE) 授權。

---

*祝您在 TeamChatUP 有個愉快且高效的通訊體驗！*

範例 kroki 流程圖
```kroki
mermaid

graph TD
  A[ Anyone ] -->|Can help | B( Go to github.com/yuzutech/kroki )
  B --> C{ How to contribute? }
  C --> D[ Reporting bugs ]
  C --> E[ Sharing ideas ]
  C --> F[ Advocating ]
```

# 服務內容

- 解答多平台使用問題
- 配置自有平台方式
- 申請特有服務流程
- 安全配置設定
- 價格方案介紹
- 