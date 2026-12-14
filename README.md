# Tickets Hunter 搶票機器人 🎫

[![GitHub release](https://img.shields.io/github/v/release/bouob/tickets_hunter?style=flat-square)](https://github.com/bouob/tickets_hunter/releases)

![Alt](https://repobeats.axiom.co/api/embed/26c8cdbc93817a90a4a12b0cc0b79bc0dc3459fd.svg "Repobeats analytics image")

**📖 前言**：因原專案 MaxBot作者 max32002/tixcraft_bot 已停止更新，本專案為後續延伸產品

**🎯 目標**：讓一般民眾與代購黃牛有相同的起跑線，用魔法對抗魔法；各位都能順利搶到大巨蛋棒球票！

> **💬 需要協助或回報問題？**
> - 💬 [加入 Discord 社群](https://discord.gg/GCE5s6W6dV) - 即時討論、問答交流、經驗分享
> - 🐛 [回報 Bug](https://github.com/bouob/tickets_hunter/issues/new?template=bug_report.md) - 確定是程式錯誤請開 Issue
> - 🚀 [提出新功能建議](https://github.com/bouob/tickets_hunter/issues/new?template=feature_request.md) - 想要新功能請點這裡
> - 💬 [檢視已知問題](https://github.com/bouob/tickets_hunter/issues?q=is%3Aissue) - 搜尋是否有人遇到相同問題
> - 📝 [更新紀錄](https://github.com/bouob/tickets_hunter/blob/main/CHANGELOG.md) - 檢視版本更新歷史

---

## 📋 專案概述

Tickets Hunter 是一個開放原始碼的多平台搶票自動化系統，支援台灣及海外主要票務網站。

**🤖 技術特色**：本專案是一項 AI 輔助軟體工程實驗 — 主要透過自然語言指令與 [Claude Code](https://claude.ai/code) 協作開發、除錯與維護，不手寫任何程式碼。從架構設計、功能實作到 PR 審查，皆由 AI 協助完成。

> **🔬 對 AI 開發有興趣？** 歡迎 Fork 本專案，嘗試使用不同的 AI / LLM 工具（如 Claude Code、[Codex](https://openai.com/codex/get-started/)、GitHub Copilot、Cursor、Windsurf、Cline 等）進行開發與研究學習，探索各種 AI 輔助開發的可能性！

### 🎪 平台支援狀態

✅ **zendriver 完全支援**

| 地區 | 支援平台 |
|------|----------|
| 🇹🇼 台灣 | 拓元 TixCraft、添翼 Teamear、獨立音樂 Indievox、KKTIX、遠大 TicketPlus、ibon、寬宏 KHAM、年代售票、UDN 售票網、全網 FamiTicket、FANSI GO、FunOne |
| 🌏 海外 | Ticketmaster SG、Cityline 買飛、HKTicketing 快達票、澳門銀河、Ticketek |

🧪 **已支援、尚未真站實測**：中職售票（中信兄弟、味全龍、富邦悍將，以及同系統的籃球隊中信特攻、富邦勇士；寬宏系統的新版網站，開發時正值季後、沒有賽事）、Ticketmaster PH（選張數頁未驗證）

---

## 🚀 快速開始

> **📖 完整教學請參閱 [使用者手冊](guide/README.md)**

| 使用方式 | 適用對象 | 教學連結 |
|----------|----------|----------|
| **🟢 執行檔版本** | 一般使用者（推薦） | [安裝與首次執行](guide/installation.md) |
| **🍎 macOS 版** | Apple Silicon Mac | [macOS 使用指南](guide/macos.md)（首次需解除 Gatekeeper 限制） |
| **🔴 Python 原始碼** | 開發者、進階使用者 | [快速入門指南](guide/quick-start.md) |

### 最簡步驟

**執行檔版本**：下載 → 解壓縮 → 雙擊 `settings.exe` → 設定 → 搶票

**Python 版本**：`pip install -r requirement.txt` → `python src/settings.py` → 設定 → 搶票

---

### 📚 使用者手冊

**📖 [完整使用者手冊入口](guide/README.md)** - 所有教學文件的統一入口

| 文件 | 說明 | 適用對象 |
|------|------|----------|
| [安裝與首次執行](guide/installation.md) | 執行檔版本完整教學 | 一般使用者 |
| [快速入門指南](guide/quick-start.md) | Python 版本快速設定 | 開發者 |
| [關鍵字與回退機制](guide/keyword-mechanism.md) | 深入理解搶票邏輯 | 所有使用者 |
| [詳細設定說明](guide/settings-guide.md) | settings.json 完整欄位參考 | 進階使用者 |
| [ibon Queue-IT 常見問題](guide/ibon-queue-it-faq.md) | ibon 虛擬等候室排隊說明 | ibon 使用者 |

---

## 🏗️ 專案架構

```
tickets_hunter/
├── 📦 src/                      # 原始碼目錄
│   ├── 🎯 核心搶票引擎
│   │   ├── nodriver_tixcraft.py    # 主迴圈與 URL 路由（zendriver）
│   │   ├── nodriver_common.py      # 共用瀏覽器基礎設施（DOM 工具、Cloudflare）
│   │   ├── platforms/              # 各平台獨立模組
│   │   │   ├── tixcraft.py         # 拓元 / Ticketmaster SG、PH / 添翼 / 獨立音樂
│   │   │   ├── kktix.py            # KKTIX
│   │   │   ├── ibon.py             # ibon（購票 / 旅遊 / 會展）
│   │   │   ├── ticketplus.py       # 遠大 TicketPlus
│   │   │   ├── famiticket.py       # 全網 FamiTicket
│   │   │   ├── kham.py             # 寬宏 / 年代售票 / UDN 售票網 / 中職售票
│   │   │   ├── fansigo.py          # FANSI GO
│   │   │   ├── cityline.py         # Cityline 買飛
│   │   │   ├── hkticketing.py      # 快達票 / 澳門銀河 / Ticketek
│   │   │   ├── funone.py           # FunOne
│   │   │   └── facebook.py         # Facebook 登入輔助
│   │   └── util.py                 # 共用工具函式（文字比對、關鍵字解析、DebugLogger）
│   ├── ⚙️ 設定介面
│   │   └── settings.py             # 現代網頁設定介面
│   ├── 📋 設定檔
│   │   └── settings.json           # 主要設定檔 (搶票參數)
│   ├── 🌐 網頁介面                   # Web UI 資源
│   │   └── www/
│   │       ├── settings.html       # 設定介面前端
│   │       ├── settings.js         # 前端互動邏輯
│   │       ├── css/                # 樣式表
│   │       ├── dist/               # 編譯後檔案
│   │       └── icons/              # 圖示資源
│   └── 🔧 輔助工具
│       ├── NonBrowser.py           # 非瀏覽器模式處理
│       └── assets/                 # 資源檔案
│           └── sounds/             # 音效檔
└── 📋 專案資訊
    ├── README.md               # 專案說明文件
    ├── CONTRIBUTING.md         # 貢獻指南
    ├── LEGAL_NOTICE.md         # 法律聲明
    ├── LICENSE                 # 授權條款
    └── requirement.txt         # Python 相依套件
```

---

## ⭐ Star History
<a href="https://www.star-history.com/#bouob/tickets_hunter&type=date&legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=bouob/tickets_hunter&type=Date&theme=dark&legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=bouob/tickets_hunter&type=Date&legend=top-left" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=bouob/tickets_hunter&type=Date&legend=top-left" />
  </picture>
</a>

---

## 📄 授權條款

本專案採用 GNU GPL 授權，遵循開源精神。使用時請遵守：
- 保持開源授權條款
- 標註原作者資訊  
- 不得用於商業牟利

**祝您搶票成功！** 🎉

---
