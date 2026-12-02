# Codex 運行日誌 — 改動說明

## 2026.12.02 05:58 標示遠端會話並在監看期間重查雲端環境

**類型**: 功能 · **檔案**: `CodexRunLog.ps1`

### 問題 - 雲端／Work 介面的會話只留下 SessionStart／SessionEnd，時間軸看起來空白，容易被誤判為漏抓；-Tail 也只在啟動時檢查雲端 exec-server

### 根因 - 雲端工具與逐字稿都在遠端，不寫本機 rollout；原本的提示只在啟動時印一次

### 修改 - Session 邊界若查不到本機 rollout，加註「可能在雲端／Work 介面」或「逐字稿與工具都在遠端」

- `-Tail` 每 15 秒重查 `exec-server --remote`，新出現時再提示一次。

**相關文件**: README.md、Docs/CodexRunLog.md

---

## 2026.11.17 03:08 偵測雲端環境 session

**類型**: 改進 · **檔案**: `CodexRunLog.ps1`

### 問題 - 雲端 session（exec-server --remote）沒有本機 rollout／hook，清單空白看起來像工具漏抓

### 根因 - 工具只讀本機檔案；雲端逐字稿與工具呼叫都在遠端，不落地

### 修改 - 掃描 codex.exe 命令列偵測 exec-server --remote，輸出環境 ID 與啟動時間

- -Diag 列出 PID、遠端 URL 與環境 ID。

**相關文件**: Docs/CodexRunLog.md

---

## 2026.11.17 02:40 時間軸顯示 Session 開始與結束

**類型**: 改進 · **檔案**: `CodexRunLog.ps1`

### 問題 - 清單只顯示工具事件；會話結束後看起來像漏抓，無法分辨是沒有新事件還是 session 已結束

### 根因 - ConvertFrom-HookEvent 只處理 PostToolUse，SessionStart／SessionEnd 被丟棄；rollout 時間軸也沒有對應的開始／結束事件

### 修改 - 解析 SessionStart／SessionEnd，顯示 [Session 開始]（含 source）與 [Session 結束]

- 會話邊界即使有 transcript 也保留；-NoActivity 仍可關閉。

**相關文件**: Docs/CodexRunLog.md

---

## 2026.11.14 19:35 新增 Codex hooks 收集器（補齊無 rollout 會話）

**類型**: 改進 · **檔案**: `CodexRunLog.ps1`

### 問題 - 有些會話沒有 rollout（例如非專案對話），清單看不到內容

只能從 Documents\Codex 的資料夾時間推測，沒有逐字稿。

### 根因 - 工具只讀 rollout-*.jsonl

非專案對話不一定寫 rollout，也不在 threads 索引。

### 修改 - hooks 收集器與讀取

- 新增 hooks/Install-Hook.ps1：安裝／移除、備份 hooks.json、檢查空白路徑
- CodexRunLog 讀取 hook 事件；transcript 存在時以 rollout 為準（避免重複、保留 exit code）
- 新增測試與文件

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.11.14 19:21 新增 -Messages（AgentMessage 可選）與覆蓋率修正

**類型**: 改進 · **檔案**: `CodexRunLog.ps1`

### 問題 - 想追 Codex 的文字回覆時，清單只有指令與動作

AgentMessage 已在 rollout 裡，但工具沒解析；Reasoning 則是空的。

### 根因 - item_completed 只處理 FileChange／McpToolCall／Extension

AgentMessage 未納入；同時發現覆蓋率提示把背景 thread 當成會話，造成誤報。

### 修改 - 新增 -Messages 顯示 AgentMessage（commentary／final_answer）

- Reasoning 不提供（summary_text／raw_content 全空）
- 覆蓋率修正：排除 subagent／guardian、logs 降為背景、比對基準改 rollout 檔最新事件
- 新增 `Documents\Codex` 非專案對話訊號
- 新增測試並同步更新文件

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.11.14 19:12 時間軸納入檔案變更／MCP／Web 搜尋事件

**類型**: 改進 · **檔案**: `CodexRunLog.ps1`

### 問題 - 清單只看得到已執行的指令

rollout 裡同時記錄了檔案變更、MCP 呼叫與 Web 搜尋（event_msg/item_completed），但工具完全忽略，看不出「除了跑指令還做了什麼」。

### 根因 - 只解析 response_item 的 tool call

舊流程只認 exec_command／shell_command，item_completed 一律跳過。

### 修改 - 解析 item_completed 事件

- 新增 -NoActivity；-Limit 改為事件數（指令與非指令共用時間軸）
- 修正非指令事件的 UTC→本地時間換算（ConvertFrom-Json 會把 timestamp 轉成 DateTime）
- 新增 Pester 測試並同步更新 README、Docs 與 TODO

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.11.14 03:42 新增本機會話覆蓋率提示

**類型**: 改進 · **檔案**: `CodexRunLog.ps1`

### 問題 - 有較新的本機會話時，清單仍停在舊指令

當 Codex App 的新會話沒有落地成 rollout 時，清單仍以舊指令（例如 11/11）為最新，卻沒有任何提示，容易誤判為排序錯誤或漏抓。

### 根因 - 只讀 rollout-*.jsonl

工具只讀 `sessions/**/rollout-*.jsonl`；Codex App 的會話不一定會寫成 rollout（App／雲端會話），因此清單的時間地平線停在最後一筆 rollout 指令。

### 修改 - 啟動時偵測 rollout 以外的本機會話

- 比對訊號：`session_index.jsonl`、`state_*.sqlite` 的 `threads`、`thread_history_*.sqlite`。
- 若本機最新會話晚於清單最新事件，於輸出末尾印出黃色提示，說明清單只涵蓋 rollout。
- `-Diag` 列出所有本機訊號；找不到 `sqlite3` 時只比對 `session_index.jsonl`，不影響主流程。
- 新增 Pester 測試，同步更新 README、Docs 與 TODO。

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.10.30 22:38 監看改用 FileSystemWatcher（事件驅動＋安全輪詢）

**類型**: 改進 · **檔案**: `CodexRunLog.ps1`

### 問題 - 閒置時仍每 2 秒掃描

`-Tail` 不論有沒有活動都固定每 2 秒枚舉檔案、比對大小。Codex 結束或撞到使用上限後，掛著仍持續耗用（雖不大，但沒有必要），也讓人懷疑是不是「卡住了」。

### 根因 - 用輪詢模擬變更通知

輪詢無法知道「有沒有變更」，只能反覆檢查。`.codex` 在本機磁碟，可以直接用 OS 的變更通知。

### 修改 - 事件驅動為主，輪詢為後援

- 以 `FileSystemWatcher`（即 Windows `ReadDirectoryChangesW`）監看 `*.jsonl`；**閒置時完全不掃描**，有寫入才喚醒，並做 250ms 防抖。
- `WaitForChanged` 的 1 秒 timeout 只為讓 `Ctrl+C` 能及時中斷；每 `-Interval` 秒（預設 60）才做一次**安全檢查**，補抓漏掉的變更（buffer overflow／網路磁碟）。
- 保留既有的「位元組位移＋半行 carry」，只讀新增內容。
- 新增 `-PollOnly`（固定輪詢，適合網路磁碟）與 `-Interval` 語意改為安全檢查間隔；無法建立 watcher 時自動退回**自適應輪詢**（2→4→…→上限）。
- 閒置時印出 `… 閒置，等待變更`，避免誤以為掛掉。
- 重構 `Read-TailBatch`（可測的增量讀取）與 `Get-SessionWatcher`；新增測試（增量／半行／watcher 設定／即時偵測）。同步更新 Get-Help、README、Docs。

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.10.30 22:25 輸出順序統一為由舊到新（最新在最下方）

**類型**: 改進 · **檔案**: `CodexRunLog.ps1`

### 問題 - 一般模式最新在上，看到尾端又是舊資料

執行 `.\CodexRunLog.ps1` 時第一筆是最新，往下讀卻越來越舊；要確認「剛剛做了什麼」得回頭看第一筆，和 `-Tail` 的方向相反。

### 根因 - 兩種模式排序方向不一致

一般模式刻意「最新在上」方便快速瀏覽，但 `-Tail` 的起始內容是「由舊到新」（新事件接在下方）。同一支工具兩種方向，造成判讀混亂。

### 修改 - 一律由舊到新

- 一般模式改為依時間升冪輸出，最新永遠在最下方，與 `-Tail` 一致。
- `Get-Help`、README、Docs 的 `-Limit` 說明同步改為「取最新 N 筆；由舊到新顯示」。

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.10.30 22:25 修正讀檔失敗導致整檔被跳過

**類型**: 修復 · **檔案**: `CodexRunLog.ps1`

### 問題 - 偶爾只顯示到前一天的舊指令

有時執行後最新只到 10/29，但 `-Diag` 顯示 10/30 的活動檔排第一，兩者對不上。

### 根因 - 讀檔例外時 `catch { continue }` 直接放棄整個檔

`Get-RecentEvents` 原本把整段讀取包在 try/catch，任一檔案開檔失敗（Codex 寫入中短暫鎖檔）或任一行解析出錯，就 `continue` 跳過整個檔；於是排名第一的活動檔被丟掉，往下讀到 83MB 的舊 session，最新時間就退回前一天。`-Diag` 只算行數、不解析，所以看起來正常。

### 修改 - 重試、逐行容錯、失敗要出聲

- 新增 `Read-SharedLinesWithRetry`：開檔失敗重試 4 次（間隔 150ms）。
- 逐行 `try/catch`：單行壞掉只略過該行，不再丟掉整個檔。
- 真的讀不到時印出 `⚠ 無法讀取，已跳過：<檔名>`，不再靜默。
- 新增測試：單行壞掉不丟檔、讀不到回傳空值。

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.10.30 22:01 修正檔案排序、新增執行結果與 -Diag

**類型**: 改進 · **檔案**: `CodexRunLog.ps1`

### 問題 - 只看到指令、看不到結果；偶爾漏掉最新指令

清單只有命令本身，沒有執行結果；`-Tail` 又偶爾停在舊內容，與 Codex 實際動作對不上。

### 根因 - 用 mtime 排序 + 沒配對 call_id

1. 活動中的 rollout 檔是開著持續寫入的，Windows 的 **mtime 不會即時更新**（實測：檔案 mtime 20:35，最後事件卻是 21:28）。用 mtime 排序並「湊滿 N 筆就停」，若過期的活動檔被排到後面，前面又有檔案湊滿，就會提早停止而漏掉最新指令。
2. 結果其實就在 rollout：`custom_tool_call_output` / `function_call_output`，以 `call_id` 與呼叫成對（實測主 session 57 calls / 57 outputs）。原本只解析呼叫端。

### 修改 - 依實際事件時間排序、配對輸出、新增診斷

- 新增 `Get-FileLastEventTime`（讀檔尾 64KB 取最後 `timestamp`）與 `Get-RolloutFilesByActivity`，改以「最後事件時間」排序（取不到才退回 mtime）。
- 新增 `Get-OutputText`／`Format-ExecOutput`／`Get-ToolOutputsFromLine`／`Join-EventsWithOutputs`：把輸出攤平、取出 `exit_code`／`wall_time_seconds`／`output`，再依 `call_id` 掛回指令。
- `Show-Output`：每筆指令下方顯示結果（exit code、耗時、輸出头尾各 N 行）；`-OutputLines` 調整行數（0 = 全部）、`-NoOutput` 關閉。
- `-Tail`：同一批到齊的呼叫／輸出直接配對；結果晚到的，之後補印「結果（較早指令）」區塊。
- 新增 `-Diag`：列出各 rollout 檔的 mtime、大小、最後事件時間、calls/outputs 數，並標示 0 指令的審查執行緒。
- Get-Help、README、Docs 參數表同步更新；新增 9 個測試（輸出解析／配對／mtime 過期排序）。

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.10.30 21:44 補齊 Get-Help 註解說明並加上防漂移測試

**類型**: 改進 · **檔案**: `CodexRunLog.ps1`、`tests/CodexRunlog.Tests.ps1`

### 問題 - Get-Help 只有語法摘要，說明形同失效

`Get-Help .\CodexRunLog.ps1 -Full` 只吐出參數語法，`.SYNOPSIS` / `.DESCRIPTION` / `.PARAMETER` / `.EXAMPLE` 全部沒有顯示；文件只能靠 Markdown 手動維護，容易與程式脫節。

### 根因 - `#requires` 擋在說明區塊前面

腳本的註解說明必須位於檔案**最開頭**（前面只能有註解與空行）；原本第 1 行是 `#requires`，導致整段說明不被辨識。且 `#Requires` 緊接在 `#>` 之後時，會被 Get-Help 當成說明的一部分（範例尾端多出 `Requires -Version 7.0`）。

### 修改 - 說明回到最前面，並以 Get-Help 為單一來源

- 把 `#Requires -Version 7.0` 移到 `param` 區塊之後，說明區塊回到檔案最開頭；`Get-Help -Full` 現在可讀到 Synopsis、Description、4 個參數、4 個具名範例與 2 個 `.LINK`。
- 補上引號樣式說明、Windows-only 註記、`-Tail` 排序行為、`.NOTES`（文件交叉連結）與 GitHub `.LINK`。
- 新增 Pester 測試「Get-Help 與文件一致性」：驗證段落齊全，且每個參數都出現在 `README.md` 與 `Docs/CodexRunLog.md`，參數改名時測試會失敗，避免文檔漂移。
- `PSScriptAnalyzerSettings.psd1` 排除 `PSUseDeclaredVarsMoreThanAssignments`（Pester `BeforeAll` 變數的已知誤報，附理由）。

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.10.30 21:38 更名為 CodexRunLog（腳本與文件）

**類型**: 變更 · **檔案**: `CodexRunLog.ps1`、`Docs/CodexRunLog.md`

### 問題 - 中文檔名不易輸入、與 repo 名稱不一致

腳本原名 `Codex運行日誌.ps1`，在跨平台／CI／指令列輸入時不便，也和 repo `CodexRunlog` 不一致。

### 根因 - 命名與專案識別脫節

檔名使用中文描述性名稱，但專案與 remote 皆為 `CodexRunLog`；文件亦沿用中文檔名，形成中英混雜。

### 修改 - 統一為 CodexRunLog

- `git mv` 將腳本更名為 `CodexRunLog.ps1`、文件更名為 `Docs/CodexRunLog.md`（保留 git 歷史）。
- 同步更新 `.EXAMPLE`、`README.md`、`TODO.md`、`tests/`、`scripts/check.ps1` 的引用，以及 ChangeHistory 內的連結目標。
- 歷史條目中的 `**檔案**` 與敘述維持原文（不改寫歷史）；`CodexRunLog.ps1` 內的說明文字「Codex 運行日誌」保留為描述性標題。

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.10.15 06:56 修正單引號／反引號 cmd 被漏抓

**類型**: 修復 · **檔案**: `Codex運行日誌.ps1`

### 問題 - 部分指令完全沒顯示，看起來像監看卡住

少數 `exec_command` 在清單中缺席（例如某次寫檔的 Python heredoc），`-Tail` 因此像停在某處、與 Codex 實際動作對不上。

### 根因 - 只認雙引號的 cmd

Codex 的 `payload.input` 會依內容改用不同引號：雙引號 `cmd:"…"`、單引號 `cmd:'…'`、反引號樣板 `cmd:\`…\``（可跨多行）。擷取器只比對雙引號，另一種寫法就整筆漏掉；此外掃描`{ }` 時也只把雙引號視為字串邊界，單／反引號內的括號會誤判。

### 修改 - 三種引號都支援

- `Get-JsField` 依序嘗試雙引號、單引號、反引號三種樣式，各自套用對應轉義還原。
- `Get-ExecFromJs` 的括號掃描改為字串感知：雙引號、單引號、反引號樣板內的 `{ }` 一律不算。
- 修正建構樣式的陣列寫法（PowerShell 逗號優先於 `+`，需加括號），並補上對應測試。

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.10.15 06:48 修正 -Tail 亂序與重播舊內容

**類型**: 修復 · **檔案**: `Codex運行日誌.ps1`

### 問題 - 監看顯示亂序、且可能冒出舊指令

`-Tail` 的起始內容以「最新在上」印出，但後續新事件是接在**最下面**，於是整體時間軸上下相反、看起來像亂序；另外，新出現的 rollout 檔（例如續接的 session）若從頭讀取，會把**較舊的指令**一併重播出來。

### 根因 - 起始排序方向與 tail 附加方向不一致，且缺少時間下限

一般模式「最新在上」符合快速瀏覽，但監看時新內容必然附加在底部，兩者方向相反才導致錯亂；而新檔以位移 0 起讀，沒有機制判斷「這批其實是舊的重播」。

### 修改 - 監看改為單一時間軸 + 時間下限過濾

- 監看模式起始內容改為**由舊到新**（最新在最底部），新事件自然往下接續，維持單一時間軸。
- 新增 `Get-MaxEventTime` / `Select-NewEvents`：以「時間下限」只輸出較新的事件，略過重播的舊內容；時間未知（null）者仍保留。
- 一般模式維持「最新在上」不變。

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.10.14 01:31 改寫主 README：說明工具用途與用法

**類型**: 文件 · **檔案**: `README.md`

### 問題 - 主 README 只有一句話

原本 README 僅一行描述，看不出工具的用途、特色與怎麼用。

### 修改 - 補成完整的專案入口

- 說明動機（Codex 不顯示完整指令）與特色（完整未截斷、語法上色、`-Tail`、可攜）。
- 加入需求、快速開始、輸出範例、參數表、資料來源說明。
- 連結完整說明、更新歷史與 TODO。

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.10.14 01:27 新增 GitHub Pages（changelogkit 匯出）與 .gitattributes

**類型**: 工具 · **檔案**: `.github/workflows/pages.yml`

### 問題 - 沒有線上的更新歷史、換行不一致

更新歷史只在本機；且 Windows `core.autocrlf` 讓每次 `git add` 都出現 LF→CRLF 警告，跨平台換行不一致。

### 修改 - 部署 Pages 並統一換行

- 新增 `.github/workflows/pages.yml`：以 `python -m pip install changelogkit` 安裝，`changelogkit export _site --branch main` 後部署到 GitHub Pages（`actions/configure-pages`／`upload-pages-artifact`／`deploy-pages`）。
- 需在 repo Settings → Pages → Source 選「GitHub Actions」。
- 新增 `.gitattributes`（`* text=auto eol=lf`）統一換行，消除 CRLF 警告。

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.10.14 01:23 新增測試向量與 CI（PSScriptAnalyzer＋跨平台）

**類型**: 測試 · **檔案**: `scripts/check.ps1`

### 問題 - 缺固定測資與自動化檢查

測試直接內嵌字串、沒有可重用的 rollout 樣本；也沒有分析器或自動化檢查把關。

### 修改 - 加入 fixtures、檢查腳本與 CI

- 新增 `tests/fixtures/sessions/…` rollout 樣本，涵蓋新版 `custom_tool_call/exec` 與舊版 `function_call/exec_command|shell_command`，並補上端到端整合測試（現共 47 個測試）。
- 新增 `scripts/check.ps1`：PSScriptAnalyzer → Pester → 冒煙測試，失敗以非 0 結束。
- 新增 `PSScriptAnalyzerSettings.psd1`，只排除 `Write-Host`／`PSUseSingularNouns`／`PSUseBOMForUnicodeEncodedFile` 並註明理由；同時修掉空 catch（改 `Write-Verbose`）與 `Set-IniValue` 的 `ShouldProcess`。
- 新增 `.github/workflows/ci.yml`：Windows／Ubuntu／macOS 三平台執行。
- 測試 fixture 路徑與預設 sessions 目錄改用 `/` 分隔，提升跨平台性。

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.10.14 01:19 新增單元測試（Pester）：轉義、擷取、語言判斷、語句展開

**類型**: 測試 · **檔案**: `tests/CodexRunlog.Tests.ps1`

### 問題 - 核心邏輯沒有測試保護

轉義、擷取、語言判斷、語句展開都是純函式，先前卻沒有測試；日後調整容易無聲改壞輸出。

### 修改 - 導入 Pester 5 單元測試

- 新增 `tests/CodexRunlog.Tests.ps1`，共 41 個測試，涵蓋 `ConvertFrom-EscapedString`、`Get-JsField`／`Get-ExecFromJs`／`Get-CommandEventsFromLine`、`Get-CodeLanguage`、`Expand-PowerShellStatements`、`Format-Line`。
- 主腳本加入 **dot-source 守衛**：`if ($MyInvocation.InvocationName -eq '.') { return }`，讓測試只載入函式、不觸發主流程。
- 執行：`Invoke-Pester .\tests\CodexRunlog.Tests.ps1 -Output Detailed`（已寫入說明文件）。

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.10.14 01:14 新增 TODO.md：跨平台與 Web 頁面規劃

**類型**: 文件 · **檔案**: `TODO.md`

### 問題 - 未開始的規劃散落無處

目前只有 Windows/PowerShell 實作，Linux／macOS 對應產物與 Web 頁面等構想沒有地方集中記錄。

### 修改 - 建立 TODO.md 統整待辦

- 收錄跨平台（Linux/macOS、`CODEX_HOME`、`NO_COLOR`）、Web 頁面（本機唯讀 GUI、即時 tail）、資料完整性、UX、工程品質等未開始項目。
- 與 `Docs/ChangeHistory.md`（已完成）互補，並在 `Docs/Codex運行日誌.md` 交叉連結。

**相關文件**: [TODO.md](../TODO.md)

---

## 2026.10.14 01:01 導入 changelogkit 建立更新歷史

**類型**: 工具 · **檔案**: `.changelog.toml`

### 問題 - 專案沒有可追蹤的更新歷史

工具演進很快，卻沒有地方記錄「改過什麼、為什麼改」，難以回頭理解脈絡。

### 修改 - 以 changelogkit 管理

- 新增 `.changelog.toml`：設定標題、`history = Docs/ChangeHistory.md`、來源 `codexrunlog`。
- 以 `changelogkit add` 建立各筆骨架，再補上問題／根因／修改內文。
- 可用 `changelogkit list`、`show`、`serve`（網頁 GUI）、`export` 檢索與匯出。

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.10.14 00:58 新增 Docs/Codex運行日誌.md 使用說明

**類型**: 文件 · **檔案**: `Docs/Codex運行日誌.md`

### 問題 - 缺少使用說明

參數、資料來源與上色規則只存在腦中，換人接手或換台電腦就難以操作。

### 修改 - 撰寫完整說明文件

- 說明緣起、資料來源（rollout JSONL 與新舊兩代格式）、用法與參數。
- 附輸出範例、上色圖例、運作原理、疑難排解、限制與待辦。

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.10.14 00:55 sessions 目錄改用 %USERPROFILE% 並支援 CodexRunlog.ini

**類型**: 功能 · **檔案**: `Codex運行日誌.ps1`

### 問題 - sessions 路徑寫死單一使用者

原字串硬編 `C:\Users\agp05\.codex\sessions`，換一台 Windows 電腦就找不到目標。

### 修改 - 自動解析並記錄設定檔

- 解析順序：`-SessionsDir` 參數 → `CodexRunlog.ini` → `%USERPROFILE%\.codex\sessions`。
- 三者皆無時提示手動輸入，並把結果寫回 `CodexRunlog.ini`（UTF-8 無 BOM）。
- ini 指到的路徑若失效會自動忽略，改找本機預設，維持可攜。
- `-SessionsDir` 為明確指定，路徑不存在時直接報錯，不退回自動解析。

**相關文件**: [CodexRunLog.md](CodexRunLog.md)

---

## 2026.10.14 00:50 修正被 Codex 佔用中的 rollout 檔讀取失敗

**類型**: 修復 · **檔案**: `Codex運行日誌.ps1`

### 問題 - 讀取進行中的 session 檔會直接拋錯

執行到一半出現 `The process cannot access the file ... because it is being used by another process`，整個程式中止。

### 根因 - 開檔共享模式太嚴

`[System.IO.File]::ReadLines` 與預設的 `Get-Content` 用了與 Codex 正在寫入相衝突的共享模式。

### 修改 - 一律以共用模式開檔

- 新增 `Open-SharedRead`，以 `FileShare.ReadWrite | Delete` 開啟檔案。
- 回溯、取 cwd、`-Tail` 三段讀取全改走共用模式。
- 逐檔包 try／catch，鎖住的檔跳過而非中斷整個輸出。

---

## 2026.10.14 00:46 修正時區（UTC→本地）並顯示專案工作目錄

**類型**: 修復 · **檔案**: `Codex運行日誌.ps1`

### 問題 - 時間少 8 小時、專案欄位全空

rollout 顯示的時間比實際早 8 小時；標頭的專案名稱整欄空白。

### 根因 - 時區 Kind 遺失；新版 exec 不帶 workdir

- `[DateTimeOffset]::Parse` 把 UTC 值當成本地時間，少算時差。
- 新版 `custom_tool_call` 的 input 不含 `workdir` 欄位。

### 修改 - 正確轉時區並補上 cwd

- 改用 `([DateTimeOffset][datetime]$ts).ToLocalTime()`，保留 UTC→本地換算。
- 讀每個 rollout 第一行 `session_meta` 的 `cwd` 當預設工作目錄，標頭顯示專案名。

---

## 2026.10.14 00:40 改讀 rollout JSONL：取用完整未截斷的指令

**類型**: 改進 · **檔案**: `Codex運行日誌.ps1`

### 問題 - 長指令被截斷

SQLite 的 `feedback_log_body` 是 Codex 的預覽版，長指令（例如 Python heredoc）會被砍在中途。

### 根因 - 資料源本身就是截斷預覽

`feedback_log_body` 存的是 `<N bytes>` 截斷預覽，取不到完整指令，非腳本問題。

### 修改 - 改讀 rollout JSONL

- 來源改為 `%USERPROFILE%\.codex\sessions\<年>\<月>\<日>\rollout-*.jsonl`。
- 取 top-level `type=response_item`：新版 `custom_tool_call/exec`（input 為 JS）、舊版 `function_call/exec_command|shell_command`（arguments 為 JSON）。
- 連帶保有完整的 `justification`（Codex 的中文說明），不再被截斷。

---

## 2026.10.14 00:26 新增 -Tail 持續監看後續新紀錄

**類型**: 功能 · **檔案**: `Codex運行日誌.ps1`

### 問題 - 只能看歷史快照

印完起始內容後，無法持續追蹤 Codex 之後又做了什麼。

### 修改 - 新增 -Tail／-Interval

- 記錄每個 rollout 檔的位元組位移，輪詢時只讀新增部分，並保留未完成的尾行。
- 新出現的 session 檔自動納入監看；以 `Ctrl+C` 結束。

---

## 2026.10.14 00:18 重寫輸出與語法上色：修正分號與大括號誤斷行、還原雙層轉義

**類型**: 修復 · **檔案**: `Codex運行日誌.ps1`

### 問題 - 上色錯誤、程式碼被弄壞

顏色互相污染；字串內的 `;` `{` `}` 被硬斷行；`\"`、`\\n` 等轉義原樣顯示。

### 根因 - 取資料與著色做法不當

- 以 `|` 切 sqlite 輸出欄位，指令本身含管線就會被截斷。
- 未還原 `feedback_log_body` 的雙層轉義（JSON + Rust-debug），直接對原始字串做全域 `-replace`。

### 修改 - 重寫擷取與上色流程

- 改以 `sqlite3 -json` + `ConvertFrom-Json` 取數，並連續還原兩次轉義取得真正指令。
- 上色改為單次掃描 tokenizer，字串／註解優先匹配，避免色碼互染。
- 僅 PowerShell 展開語句：字串外用 `;{}` 斷行縮排，`for(;;)` 以括號深度保護。
- 依語言上色：PowerShell、Python、JavaScript、Shell(git)。

---
