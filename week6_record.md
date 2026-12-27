# Week 6 Agent Runtime 整合實作

## 一、實作目的

本週將前五週的功能整合成一套 Agent Runtime，
讓使用者可以透過命令列輸入任務，
由 AI 自動選擇工具、執行工具、處理錯誤，
最後產生完整的回答並記錄執行過程。

## 二、整合功能

| 週次 | 實作功能 |
|---|---|
| Week 1 | 呼叫 AI 模型 API |
| Week 2 | 工具描述與工具分派 |
| Week 3 | 執行迴圈與對話狀態 |
| Week 4 | 多工具與錯誤回填 |
| Week 5 | 執行紀錄與安全限制 |
| Week 6 | 命令列整合與自訂功能 |

## 三、自訂功能設計

本次新增 search_notes 關鍵字搜尋工具。

原本 AI 需要先列出資料夾中的檔案，
再逐一讀取檔案內容，才能找出符合關鍵字的資料。

新增搜尋工具後，Python 可以直接搜尋文字檔案，
並回傳符合關鍵字的檔名、行號及內容，
減少 AI 呼叫工具的次數。

## 四、測試任務

請搜尋所有筆記中包含 Python 的內容，
並列出檔名與行號。

測試資料：

- data/note.txt
- data/python.txt

## 五、修改前測試

執行指令：

python harness.py --no-search "請搜尋所有筆記中包含 Python 的內容，並列出檔名與行號"

執行過程：

1. 呼叫 list_files，取得兩個檔案名稱。
2. 呼叫 read_file，讀取 note.txt。
3. 呼叫 read_file，讀取 python.txt。
4. AI 整理搜尋結果並完成任務。

工具呼叫次數：3 次

執行時間：約 13.80 秒

停止原因：completed

## 六、修改後測試

執行指令：

python harness.py "請搜尋所有筆記中包含 Python 的內容，並列出檔名與行號"

執行過程：

1. 呼叫 search_notes，搜尋 Python 關鍵字。
2. 工具直接回傳符合條件的資料。
3. AI 整理搜尋結果並完成任務。

工具呼叫次數：1 次

執行時間：約 4.85 秒

停止原因：completed

## 七、修改前後比較

| 比較項目 | 修改前 | 修改後 |
|---|---|---|
| 搜尋工具 | 無 | search_notes |
| 工具呼叫次數 | 3 次 | 1 次 |
| 執行時間 | 13.80 秒 | 4.85 秒 |
| 搜尋檔案數量 | 2 個 | 2 個 |
| 符合結果 | 4 筆 | 4 筆 |
| 停止原因 | completed | completed |

## 八、執行紀錄差異

透過 week6_trace.jsonl 可以觀察修改前後的差異。

修改前的紀錄：

- search_enabled：false
- Step 1：list_files
- Step 2：read_file（note.txt）
- Step 3：read_file（python.txt）
- stop_reason：completed

修改後的紀錄：

- search_enabled：true
- Step 1：search_notes（Python）
- stop_reason：completed

從紀錄中的 step、tool 和 time 欄位，
可以觀察工具呼叫次數及執行時間的差異。

## 九、實際搜尋結果

| 檔名 | 行號 | 內容 |
|---|---|---|
| note.txt | 1 | Python 是一種程式語言。 |
| python.txt | 1 | Python 是一種容易學習的程式語言。 |
| python.txt | 2 | Python 可以用於人工智慧與資料分析。 |
| python.txt | 3 | Python 可以透過 requests 套件呼叫 API。 |

## 十、結論與心得

透過這次六週的實作，我從一開始的 API 呼叫，
逐漸學會如何讓 AI 使用工具、保存對話紀錄、
處理錯誤及限制執行範圍。

在自訂功能的部分，我加入關鍵字搜尋工具，
並使用相同任務進行修改前後的比較。

本次測試中，工具呼叫次數從 3 次減少到 1 次，
而且兩次都成功找到相同的四筆資料。

雖然執行時間也有所縮短，但實際時間仍可能受到
網路狀況及模型回應速度影響。

這次實作讓我了解到工具設計會影響 AI 的執行效率，
也讓我更加了解 Agent Runtime 的運作方式。python harness.py "請先使用 read_file 讀取 missing.txt，如果失敗就使用 list_files 尋找其他檔案，再讀取 note.txt 並整理重點"