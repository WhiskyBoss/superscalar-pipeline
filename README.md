# 亂序執行視覺化 Superscalar OoO Pipeline

單檔 `index.html`（zh-Hant、無外部相依、行動優先），cycle-level 的 out-of-order 執行模擬器。

## 功能
- 小型指令集：ADD/SUB/MUL/AND/OR、ADDI、LOAD、STORE、BEQ/BNE、NOP，含標籤與自訂程式編輯器。
- 真實機制：暫存器重新命名（物理暫存器池、free list、commit 時釋放舊映射）、Reservation Stations（運算元就緒才 issue）、Reorder Buffer（依序 commit）、分支誤預測 flush（回復 rename 表快照）。
- 可調：發射寬度、ROB 大小、ALU/MUL/MEM/BR 功能單元數；單步或執行到結束；IPC、flush、dispatch 停頓統計；ROB/RS/rename 表/指令時間軸視覺化；靜態 RAW/WAR/WAW 相依分析。
- 預設程式：相依鏈、ILP 豐富、記憶體瓶頸、分支誤預測 flush。

## 原理
每 cycle 依 Commit → Writeback → Issue → Dispatch/Rename → Fetch 推進；指令不跨階段。延遲 ALU/BR 1、MUL 3、LOAD 3、STORE 2 cycles；功能單元 pipelined。

## Caveats
教育用途簡化模型：分支一律預測 Not-Taken；STORE 於 execute 寫記憶體（真實機器於 commit）；LOAD 保守等待較舊 STORE；無 cache miss/TLB/例外/store-to-load forwarding/分支預測器。不代表任何真實處理器。
