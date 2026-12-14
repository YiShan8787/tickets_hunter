# tickets-hunter skill

> **測試環境**：Claude Sonnet 4.6（成功搶票紀錄：BigBang 2/26 加場 2 張 ✅、蔡依林 PLEASURE 4 張 ✅）

## 啟動前必問

Skill 啟動後，**先問使用者兩個問題再動作**：

1. **要搶誰的票？**（填寫 settings_*.json 的活動 URL 與設定檔）
2. **要搶哪些價位？**（填寫 `area_keyword`，格式見下方說明）

確認後再啟動 Python，不得擅自用舊設定直接開搶。

---

## 用途
用 D:\work_git\tickets_hunter 自動搶票（寬宏 KHAM / 遠大 TicketPlus）。
帳密存在各 settings_*.json，不寫在 skill 裡。

---

## 快速啟動

```powershell
$py = "C:\Users\tas287\AppData\Local\Programs\Python\Python311\python.exe"
$dir = "D:\work_git\tickets_hunter\src"
```

### 寬宏 KHAM (BigBang 2/26 加場) — 已完成 ✅
```powershell
Start-Process $py -ArgumentList "nodriver_tixcraft.py --input settings_bigbang2.json" -WorkingDirectory $dir -PassThru -RedirectStandardOutput "$dir\bigbang2_output.log" -RedirectStandardError "$dir\bigbang2_error.log"
Start-Process $py -ArgumentList "nodriver_tixcraft.py --input settings_bigbang3.json" -WorkingDirectory $dir -PassThru -RedirectStandardOutput "$dir\bigbang3_output.log" -RedirectStandardError "$dir\bigbang3_error.log"
```

### 遠大 TicketPlus (蔡依林 PLEASURE)
```powershell
Start-Process $py -ArgumentList "nodriver_tixcraft.py --input settings_jolin.json" -WorkingDirectory $dir -PassThru -RedirectStandardOutput "$dir\jolin_output.log" -RedirectStandardError "$dir\jolin_error.log"
Start-Process $py -ArgumentList "nodriver_tixcraft.py --input settings_jolin2.json" -WorkingDirectory $dir -PassThru -RedirectStandardOutput "$dir\jolin2_output.log" -RedirectStandardError "$dir\jolin2_error.log"
```

### 重啟（清除舊 Chrome profile）
```powershell
# 停舊的
Get-CimInstance Win32_Process -Filter "Name='python.exe'" |
    Where-Object { $_.CommandLine -like "*jolin*" } |
    ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }
Get-CimInstance Win32_Process -Filter "Name='chrome.exe'" |
    Where-Object { $_.CommandLine -like "*chrome_jolin*" } |
    ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }
Start-Sleep -Seconds 3
Remove-Item -Recurse -Force "D:\work_git\tickets_hunter\chrome_jolin" -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force "D:\work_git\tickets_hunter\chrome_jolin2" -ErrorAction SilentlyContinue
# 再啟動
```

---

## 設定檔一覽

| 檔案 | 平台 | 活動 | Port | Chrome Profile | ticket_number | area_keyword |
|------|------|------|------|----------------|---------------|--------------|
| settings_bigbang2.json | KHAM | BigBang 2/26 加場 | 16890 | chrome_bigbang2 | 2 | — |
| settings_bigbang3.json | KHAM | BigBang 2/26 加場 | 16891 | chrome_bigbang3 | 2 | — |
| settings_jolin.json | TicketPlus | 蔡依林 032981c5… | 16888 | chrome_jolin | 2 | "NT.2,990","NT.990" |
| settings_jolin2.json | TicketPlus | 蔡依林 (instance 2) | 16892 | chrome_jolin2 | 2 | "NT.2,990","NT.990" |

**蔡依林活動 URL**：https://ticketplus.com.tw/activity/032981c587736fb2fd1b3701dc9909ff

---

## TicketPlus 流程與 URL

| 步驟 | URL | 說明 |
|------|-----|------|
| 活動主頁 | /activity/032981c5… | 選日期/票區 |
| 訂單建立 | /order/…/`<order_id>` | 點下一步後進 queue |
| 座位確認 | /confirmSeat/…/`<order_id>` | queue 通過後選座 |
| 訂單確認 | /confirm/…/`<order_id>` | 確認座位 |
| 付款結帳 | /checkout 或跳轉銀行頁 | **使用者手動付款** |

**進付款頁後一律由使用者手動完成付款（禁止自動付款）**

---

## KHAM 已知 URL 結構

| 頁面 | URL Pattern |
|------|-------------|
| 廠次主頁 | UTK0201_00.aspx?PRODUCT_ID=P1FR3RBV |
| 票區選擇 | UTK0201_000.aspx?PERFORMANCE_ID=&PRODUCT_ID= |
| 票數+驗證碼 | UTK0201_001.aspx |
| 結帳 | UTK0206_.aspx |
| 訂單確認 | UTK0302_.aspx（付款完成後） |

BigBang 2/26 加場 PRODUCT_ID = `P1FR3RBV`

---

## area_keyword 格式（重要）

票區文字格式範例：`B2平面 A10區 熱賣中NT.6,990`、`L2看台222區 剩餘 2NT.4,990`

| 設定值 | 效果 | 說明 |
|--------|------|------|
| `990` | 誤匹配 2,990 / 4,990 / 6,990 | 太寬鬆，不用 |
| `"NT.2,990","NT.990"` | 只匹配 2990 或 990 票區 | 推薦 |
| `"NT.2,990"` | 只匹配 2990 票區 | 更嚴格 |
| `""` (空) | 任意票區都選 | 不限制 |

格式規則（util.is_text_match_keyword）：
- 無引號：整個字串做 substring 匹配
- `"a","b"`：OR，text 含 a 或含 b
- `"a b"`：AND，text 同時含 a 且含 b

---

## 重要設定鍵

```json
{
  "ticket_number": 2,
  "auto_reload_page_interval": 1,
  "area_auto_select": {
    "enable": true,
    "mode": "random",
    "area_keyword": "\"NT.2,990\",\"NT.990\""
  },
  "advanced": {
    "user_data_dir": "D:/work_git/tickets_hunter/chrome_jolin",
    "server_port": 16888
  }
}
```

---

## 常見問題與修復

### Chrome WebSocket 斷連 (silent_ws_errors 暴增)
原因：新 Python 連上了舊 Chrome session。
修復順序：**先殺 Chrome → 確認 0 個 → 清 profile → 啟動 Python**

### area_keyword 匹配到錯誤票區
原因：用 `990` 會匹配到 4,990、6,990。
修復：改用 `"NT.2,990","NT.990"`（含 NT. prefix 避免誤中）

### Python 找不到 zendriver
使用完整路徑：`C:\Users\tas287\AppData\Local\Programs\Python\Python311\python.exe`

### 兩個 instance 同時搶到
會有兩筆訂單，只付其中一筆，另一筆放棄即逾時取消。

### KHAM Area rows = 0
selector 已改為 `table#salesTable > tbody > tr`，Python 過濾 header row。
若 ticket_number > remaining → 把 ticket_number 改為 1。

### KHAM 卡在同一廠次
5-strike 邏輯：連續 5 次 0 rows → 回 homepage 換廠次。
homepage 必須設為主頁 (UTK0201_00)，不能是直連 area URL。

---

## kham.py 關鍵改動

1. 移除 lightblue price filter（KHAM domain 不適用）
2. Click guard (`date_last_clicked_time`)：防止每秒重複點廠次開多視窗
3. Area selector 改為 `table#salesTable > tbody > tr`，Python 過濾 header row
4. 5-strike zone cycling：`consecutive_zero_area >= 5` → `tab.get(homepage)`
5. PERFORMANCE_ID 採集 JS selector：`#PerformanceListTable table.ss tr`

---

## 注意事項

- Python 需 3.11.9（3.13+ 不支援 ddddocr/onnxruntime）
- 每個 instance 需獨立 `server_port` 和 `user_data_dir`
- 帳密不得出現在 log 或 commit 中
- 進付款頁後一律由使用者手動付款
