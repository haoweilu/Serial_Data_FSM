# Serial to Parallel Data Receiver Experiment

本專案是一個基於 Verilog 實現的**序列資料（Serial）轉並列資料（Parallel）實驗電路**。透過有限狀態機（FSM）與計數器控制，將串列輸入的資料在特定狀態下精準移位，最終組合成 8-bit 的並列輸出資料。

本專案使用開源工具 **Icarus Verilog** 進行編譯與模擬，並透過 **GTKWave** 進行波形觀測。

---

## 🛠️ 系統架構與設計原理

本電路核心由有限狀態機（FSM）、時序控制計數器（Counter）以及移位暫存器（Shift Register）組成。

### 1. 有限狀態機 (FSM) 狀態轉移
狀態機共包含四個狀態，採用雙 always 塊（時序邏輯更新狀態，組合邏輯判斷下一狀態）設計：
*   **`idle`**：系統初始與閒置狀態。
*   **`start`**：接收到啟動訊號 `in` 後進入此狀態，準備開始接收資料。
*   **`data`**：資料接收與移位狀態。在此狀態下，計數器 `cnt` 開始累加，電路一拍一拍地將 `in` 訊號移位吸入。
*   **`stop`**：資料接收完畢後的結束與確認狀態。
*   **`error`**：異常處理狀態，若傳輸條件不符則會卡在此處。

### 2. 暫存器輸出 (Registered Output)
為了確保輸出訊號的穩定度、消除組合邏輯可能帶來的毛刺（Glitch），並提升電路整體的運作頻率，`output_data` 採用了**時序邏輯（Registered Output）**架構：
*   只有在 `posedge clk` 的上升緣時，資料才會進行右移與鎖存：`output_data <= {in, output_data[7:1]};`
*   這確保了一個時脈週期精準移位一次，展現了時序電路的穩定性。

---

## 📦 檔案結構

*   `serial_rx.v`：序列接收器主程式（包含 FSM、計數器與移位暫存器）。
*   `tb_serial_experiment.v`：專為 iverilog / GTKWave 撰寫的測試平台（Testbench），內含 `$dumpfile` 輸出設定。

---

## 🚀 模擬與波形驗證 (Icarus Verilog + GTKWave)

### 1. 執行模擬環境準備
請確保你的電腦已安裝 `iverilog` 與 `gtkwave`。在終端機（Terminal）中切換至專案資料夾，並依序輸入以下指令：

```bash
# 編譯 Verilog 設計與測試平台
iverilog -o sim.vvp serial_rx.v tb_serial_experiment.v

# 執行模擬，產生波形檔 (sim_wave.vcd)
vvp sim.vvp

# 使用 GTKWave 開啟波形進行觀測
gtkwave sim_wave.vcd &
