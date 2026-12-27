# 115-backend Agent Runtime 整合實作

## 一、專案介紹

本專案整合第一週至第六週的實作內容，使用 Python
搭配 NVIDIA NIM API，建立一套可以透過命令列操作的
AI 筆記助理。

使用者只需要輸入任務，AI 就能自動選擇工具、
執行工具、處理錯誤，並根據工具結果產生最終回答。

## 二、開發環境

- Python 3.10
- Visual Studio Code
- Windows PowerShell
- NVIDIA NIM API
- 模型：qwen/qwen4-35b-a3b
- Python 套件：requests

## 三、六週實作內容

| 週次 | 實作內容 | 程式檔案 |
|---|---|---|
| Week 1 | 第一次模型 API 呼叫 | week1_single_call.py |
| Week 2 | 工具描述與分派 | week2_tool_dispatch.py |
| Week 3 | 執行迴圈與對話狀態 | week3_agent_loop.py |
| Week 4 | 多工具與錯誤回填 | week4_multi_tools.py |
| Week 5 | 執行紀錄與安全限制 | week5_runtime.py |
| Week 6 | Agent Runtime 整合 | harness.py |

## 四、安裝方式

### 1. 下載專案

```bash
git clone https://github.com/b11417008-jpg/115-backend.git
cd 115-backend
```

### 2. 安裝套件

```bash
python -m pip install requests
```

### 3. 設定 API Key

請先至 NVIDIA 平台申請 API Key。

https://build.nvidia.com/

Windows PowerShell：

```powershell
$env:NVIDIA_API_KEY = [System.Net.NetworkCredential]::new("", (Read-Host "API Key" -AsSecureString)).Password
```

執行後輸入自己的 API Key。

Linux / macOS（Bash）：

```bash
read -rsp "API Key: " NVIDIA_API_KEY
export NVIDIA_API_KEY
```

本專案透過環境變數讀取 API Key，
不需要將金鑰直接寫入程式碼。

## 五、執行方式

請在專案根目錄執行以下指令。

主要執行入口為 harness.py，並引用 week5_runtime.py
中的工具與 API 設定，因此兩個檔案都需要保留。

### 1. 搜尋筆記關鍵字

```bash
python harness.py "請搜尋所有筆記中包含 Python 的內容，並列出檔名與行號"
```

### 2. 讀取筆記並整理重點

```bash
python harness.py "請讀取 note.txt 並整理三個重點"
```

### 3. 測試工具失敗後自動補救

```bash
python harness.py "請先使用 read_file 讀取 missing.txt，如果失敗就使用 list_files 尋找其他檔案，再讀取 note.txt 並整理重點"
```

### 4. 預覽工具動作

```bash
python harness.py --dry-run "請搜尋所有筆記中包含 Python 的內容"
```

此模式仍會呼叫 AI 模型，但不會實際執行工具。

### 5. 停用自訂搜尋功能

```bash
python harness.py --no-search "請搜尋所有筆記中包含 Python 的內容，並列出檔名與行號"
```

此模式用來比較新增搜尋工具前後的差異。

若系統使用 python3 指令，可將上述 python 改為 python3。

## 六、工具介紹

| 工具名稱 | 功能 |
|---|---|
| list_files | 列出 data 資料夾中的文字檔案 |
| read_file | 讀取指定文字檔案 |
| search_notes | 搜尋筆記關鍵字並回傳檔名、行號及內容 |

## 七、Agent Runtime 執行流程

1. 使用者輸入任務。
2. 程式將任務傳送給 AI 模型。
3. AI 決定是否需要使用工具。
4. Python 根據工具名稱及參數執行對應函式。
5. 將工具執行結果加入對話紀錄。
6. 再次呼叫 AI 模型。
7. 重複上述流程，直到任務完成或觸發停止條件。
8. 將執行過程儲存至紀錄檔。

## 八、錯誤處理示範

實際測試讀取不存在的 missing.txt。

| 步驟 | 執行工具 | 執行結果 |
|---|---|---|
| Step 1 | read_file | 找不到 missing.txt |
| Step 2 | list_files | 找到 note.txt 和 python.txt |
| Step 3 | read_file | 成功讀取 note.txt |
| 最後 | AI 回答 | 完成內容整理 |

程式會將錯誤訊息回填給模型，讓模型根據
執行結果改用其他工具完成任務。

本次測試停止原因為 completed。

## 九、安全限制與執行邊界

| 限制項目 | 設定 |
|---|---|
| 最大工具呼叫次數 | 5 次 |
| 逾時設定 | 180 秒 |
| 允許讀取範圍 | data 資料夾 |
| 允許檔案格式 | .txt |
| 單一檔案讀取上限 | 3000 字元 |
| 搜尋結果上限 | 20 筆 |
| 預覽模式 | --dry-run |

程式會檢查執行時間及檔案路徑，
避免持續呼叫工具或讀取指定範圍外的檔案。

## 十、執行紀錄

第六週執行紀錄會自動追加至 week6_trace.jsonl。

第五週測試紀錄保存在 week5_trace.jsonl。

| 欄位 | 說明 |
|---|---|
| time | 執行時間 |
| step | 執行步驟 |
| tool | 工具名稱 |
| result | 工具參數及執行結果 |
| stop_reason | 停止原因 |

### 停止原因

| 停止原因 | 說明 |
|---|---|
| completed | 模型完成回答 |
| max_steps | 達到工具呼叫次數上限 |
| timeout | 執行逾時 |
| dry_run | 預覽模式結束 |
| api_error | API 呼叫發生錯誤 |

## 十一、自訂功能設計

本專案新增 search_notes 關鍵字搜尋工具。

原本 AI 需要列出資料夾中的檔案，
再逐一讀取檔案內容，才能搜尋指定關鍵字。

新增搜尋工具後，可以直接由 Python 搜尋筆記，
並回傳符合條件的檔名、行號及內容。

搜尋時不區分英文大小寫。

## 十二、修改前後比較

使用相同任務進行實際測試。

測試任務：

請搜尋所有筆記中包含 Python 的內容，
並列出檔名與行號。

| 比較項目 | 修改前 | 修改後 |
|---|---|---|
| 自訂搜尋功能 | 無 | 有 |
| 工具呼叫次數 | 3 次 | 1 次 |
| 執行時間 | 約 13.80 秒 | 約 4.85 秒 |
| 搜尋檔案數量 | 2 個 | 2 個 |
| 搜尋結果 | 4 筆 | 4 筆 |
| 停止原因 | completed | completed |

### 執行紀錄差異

修改前：

- search_enabled 為 false
- Step 1：list_files
- Step 2：read_file，讀取 note.txt
- Step 3：read_file，讀取 python.txt

修改後：

- search_enabled 為 true
- Step 1：search_notes，搜尋 Python

可以從 week6_trace.jsonl 的 search_enabled、
step、tool 及 time 欄位觀察兩次執行的差異。

本次測試工具呼叫次數減少約 66.7%，
兩次皆成功找到相同的四筆資料。

執行時間可能受到網路及模型回應速度影響。

## 十三、測試資料

| 檔案名稱 | 內容 |
|---|---|
| data/note.txt | Python 與 Agent Runtime 基本介紹 |
| data/python.txt | Python 應用、API、JSON 與 GitHub |

## 十四、注意事項

- 執行前需要設定 NVIDIA_API_KEY。
- 執行時需要網路連線。
- 請勿上傳 API Key 或 .env 檔案。
- 測試資料請勿包含個人隱私資訊。
- 工具結果會傳送給 AI 模型並寫入執行紀錄。
- AI 每次產生的回答及工具呼叫順序可能不同。

## 十五、學習心得

透過六週的實作，我從基本的 API 呼叫開始，
逐漸了解 AI 如何使用工具、保存對話狀態、
處理錯誤以及記錄執行過程。

在整合實作中，我加入了關鍵字搜尋功能，
並透過實際測試比較修改前後的差異。

這次專案讓我更加了解 Agent Runtime 的運作方式，
也讓我學習到程式設計除了功能之外，
還需要考慮執行效率、錯誤處理及安全性。