# Nand2Tetris 作業系統 (Jack OS) 設計與運作原理

## 1. 概述 (Overview)

在 **Nand2Tetris** 專案（第 12 章）中，我們在自建的 **Hack 硬體平台** 與 **Jack 程式語言** 之上，實作了一個輕量級的作業系統——**Jack OS**。

由於 Hack CPU 是一個極簡的 16 位元架構（硬體僅支援加減法與基礎位元運算，沒有硬體乘除法指令、沒有浮點數運算器，也沒有獨立的 GPU 或檔案系統），Jack OS 的核心任務是**填補硬體與高階應用程式之間的鴻溝**。它以 Jack 語言本身編寫，扮演著「標準函式庫（Standard Library）」與「硬體抽象層（HAL）」的雙重角色，為應用程式提供數學運算、動態記憶體管理、圖形繪製、文字輸出與鍵盤輸入等基礎服務。

---

## 2. 系統架構與啟動流程 (Architecture & Bootstrapping)

Jack OS 由 **8 個核心類別（模組）** 組成，編譯後會成為 8 個 `.vm` 檔案（`Math.vm`, `Memory.vm`, `Array.vm`, `String.vm`, `Output.vm`, `Screen.vm`, `Keyboard.vm`, `Sys.vm`），並與使用者的應用程式 `.vm` 檔案一同連結（Link）執行。

### 系統啟動流程 (`Sys.init`)
當 Hack 電腦通電或重置時，底層的 VM 啟動碼（Bootstrap Code）會設定好堆疊指標（SP）並呼叫 `Sys.init()`。`Sys.init()` 負責依序喚醒整個作業系統的各個子系統：

```text
[Hack 硬體重置]
       │
       ▼
  VM Bootstrap ──► 呼叫 Sys.init()
                        │
                        ├──► Memory.init()   (建立 Heap 自由記憶體鏈結串列)
                        ├──► Math.init()     (初始化 2 的次方查找表)
                        ├──► Screen.init()   (初始化預設畫筆顏色與狀態)
                        ├──► Output.init()   (載入 8x11 點陣字型與游標位置)
                        ├──► Keyboard.init() (初始化鍵盤狀態)
                        │
                        ├──► Main.main()     (將控制權交給使用者應用程式)
                        │
                        └──► Sys.halt()      (程式結束後進入無窮迴圈停機)
```

---

## 3. 記憶體映射與管理機制 (Memory Map & Management)

Hack 平台擁有 32K（$0 \sim 32767$）的 16 位元資料記憶體（RAM），Jack OS 嚴格規範了各區塊的用途：

| 記憶體位址範圍 | 大小 (Words) | 用途說明 | 管理模組 |
| :--- | :--- | :--- | :--- |
| `0` – `15` | 16 | 虛擬暫存器 (`SP`, `LCL`, `ARG`, `THIS`, `THAT`, `R5-R15`) | VM Translator |
| `16` – `255` | 240 | 靜態變數區 (`Static` variables) | VM Translator |
| `256` – `2047` | 1,792 | 系統堆疊區 (`Stack`，存放函式呼叫與區域變數) | VM Translator |
| `2048` – `16383` | 14,336 | **堆積區 (`Heap`，動態物件與陣列配置)** | `Memory` / `Array` |
| `16384` – `24575` | 8,192 | **螢幕記憶體映射區 (`Screen Memory Map`，$512 \times 256$ 像素)** | `Screen` / `Output` |
| `24576` | 1 | **鍵盤記憶體映射暫存器 (`Keyboard Memory Map`)** | `Keyboard` |

### 動態記憶體配置演算法 (`Memory.alloc` & `Memory.deAlloc`)
Jack 語言支援透過 `Array.new()` 與物件建構子動態配置記憶體，底層皆由 `Memory.alloc(size)` 處理：
1. **資料結構**：在 Heap 區段（`2048` 起）維護一個 **Free List（自由記憶體鏈結串列）**。每個空閒區塊包含兩個標頭資訊（Header）：
   * `block[0]` (`next`)：指向下一個空閒區塊的記憶體位址（若無則為 `null` / `0`）。
   * `block[1]` (`length`)：該空閒區塊的可用長度。
2. **配置策略 (`alloc`)**：採用 **First-Fit（首次適配）** 或 **Best-Fit（最佳適配）** 演算法遍歷 Free List，尋找大小足夠容納 `size + 2`（含標頭）的區塊。找到後從區塊尾端切割出所需空間回傳，並將配置區塊的長度記錄在 `baseAddress[-1]`，以便未來回收。
3. **回收機制 (`deAlloc`)**：直接讀取 `object[-1]` 得知該物件佔用的大小，並將其重新串接回 Free List 的末端（或依位址順序插入以進行碎片合併）。

---

## 4. 核心模組設計與演算法解析 (Core Modules)

### 4.1 `Math`：軟體模擬算術運算
由於 Hack ALU 僅支援加法與減法，編譯器會將程式碼中的 `*` 與 `/` 自動編譯為對 `Math.multiply` 和 `Math.divide` 的呼叫。
* **乘法 (`multiply(x, y)`)**：採用**二進位直式乘法（Shift-and-Add）**。利用預先建立的 `twoToThe[16]` 陣列（儲存 $2^0 \sim 2^{15}$）檢查乘數 `y` 的第 $i$ 個位元是否為 1，若是則將被乘數累加至結果中，並在每一步將被乘數左移一位（`shiftedX = shiftedX + shiftedX`）。時間複雜度為 $O(n)$，其中 $n=16$ 為位元寬度。
* **除法 (`divide(x, y)`)**：採用**遞迴倍增減法**。透過遞迴計算 `q = divide(x, 2 * y)`，大幅減少減法次數，將時間複雜度從線性降低至 $O(\log n)$（最多 16 次遞迴即可完成）。
* **平方根 (`sqrt(x)`)**：採用**二分搜尋法（Binary Search）**，從最高位元 $j = 7$（即 $n/2 - 1$）向下測試 $(y + 2^j)^2 \le x$ 是否成立（同時檢查溢位條件 $> 0$），在固定的 8 個步驟內求得整數平方根。

### 4.2 `Screen`：記憶體映射圖形引擎
Hack 螢幕為 $512 \times 256$ 的單色（黑白）顯示器，對應 RAM 位址 `16384` 到 `24575`（共 8,192 個 16-bit Word，$8192 \times 16 = 131,072$ 像素）。
* **像素定址公式**：座標 $(x, y)$ 對應的記憶體位址與位元遮罩為：
  $$\text{address} = 16384 + (y \times 32) + (x / 16)$$
  $$\text{bit} = x \bmod 16$$
  透過位元運算（`OR` 畫黑點、`AND` 畫白點）精準修改單一像素，而不影響同一個 Word 中的其他 15 個像素。
* **幾何圖形最佳化**：
  * **畫線 (`drawLine`)**：針對水平線與垂直線進行特殊最佳化；斜線則採用純整數運算的 **Bresenham 直線演算法**（透過誤差累積變數 `diff` 決定往 X 或 Y 方向步進，完全避免浮點數與乘除法）。
  * **畫矩形 (`drawRectangle`)** 與 **畫圓 (`drawCircle`)**：直接利用快速水平線繪製（甚至以整個 16-bit Word 為單位批量寫入記憶體）來填充內部區域，大幅提升繪圖幀率。

### 4.3 `Output`：點陣字型與文字終端機
Hack 硬體本身沒有文字模式（Text Mode），所有文字都必須以「圖形」的方式畫在螢幕上。
* **字型系統**：`Output` 內建了一套完整的 ASCII 點陣字型表（每個字元寬 8 像素、高 11 像素，包含 1 像素邊距），將畫面劃分為 **23 列 $\times$ 64 行** 的文字網格。
* **游標管理**：維護全域座標 `(cursorRow, cursorCol)`。每次呼叫 `printChar` 時，讀取該字元的 11 個點陣橫列資料，透過位元操作寫入對應的螢幕記憶體位址，並自動推進游標與處理換行（`println`）及退格（`backSpace`）。

### 4.4 `Keyboard`：輪詢式 I/O 與緩衝輸入
* **硬體介面**：鍵盤狀態直接映射到 RAM 位址 `24576`。當沒有按鍵被按下時，該位址的值為 `0`；當有按鍵按下時，該位址會即時反映該按鍵的 ASCII 碼（或功能鍵代碼，如方向鍵 `130-133`、Backspace `129`、Enter `128`）。
* **輸入處理機制**：
  * `keyPressed()`：直接讀取 `Memory.peek(24576)`。
  * `readChar()`：透過輪詢迴圈（Polling）等待按鍵按下，記錄鍵值後，**必須再等待按鍵放開**（直到記憶體恢復為 `0`）才回傳字元，藉此防止單次按鍵被重複讀取，並自動呼叫 `Output.printChar` 將字元回顯（Echo）到螢幕上。
  * `readLine()` 與 `readInt()`：基於 `readChar()` 迴圈組裝字串，支援 `BackSpace` 刪字與 `Enter` 確認輸入。

### 4.5 `Array` 與 `String`：基礎資料結構抽象
* **`Array`**：作為 `Memory.alloc` 與 `Memory.deAlloc` 的薄封裝（Wrapper），提供語意更清晰的陣列建立與銷毀介面。在 Jack 語言中，陣列本質上就是指向 Heap 記憶體的指標，透過 `arr[i]` 語法糖轉換為指標偏移運算 `*(arr + i)`。
* **`String`**：在 Heap 中配置一塊固定最大容量（`maxLength`）的字元陣列，並額外維護一個 `length` 欄位記錄當前字串長度。提供動態增刪字元（`appendChar`, `eraseLastChar`）以及**字串與整數的雙向轉換**（`intValue` 與 `setInt`，透過對 `10` 取餘數與除法遞迴拆解十進位數字）。

### 4.6 `Sys`：系統控制與時間延遲
* **`Sys.wait(duration)`**：由於 Hack 平台沒有硬體計時器（Hardware Timer）或中斷機制（Interrupts），`Sys.wait` 採用**忙等待（Busy-Waiting）**迴圈，根據模擬器或硬體的執行速度校準一個常數迴圈次數，以實現近似毫秒（ms）等級的延遲。
* **`Sys.error(errorCode)`**：當應用程式發生除以零、記憶體不足或陣列溢位等執行期錯誤時，統一在螢幕上印出 `"ERR<errorCode>"` 並呼叫 `Sys.halt()` 終止系統運行。

---

## 5. 模組相依性總覽 (Module Dependency)

```text
  [ 使用者應用程式 (Main) ]
             │
             ▼
  ┌──────────┴──────────┐
  │       Sys.jack      │ ◄── 系統進入點與錯誤處理
  └──────────┬──────────┘
             │
    ┌────────┼────────┬────────────┐
    ▼        ▼        ▼            ▼
 Output   Screen   Keyboard     String
    │        │        │            │
    └────┬───┴────────┴─────┬──────┘
         ▼                  ▼
       Math               Array
         │                  │
         └────────┬─────────┘
                  ▼
               Memory       ◄── 最底層直接操作 RAM 陣列 (RAM[0..24576])
```

## 6. 總結

Jack OS 雖然程式碼總量僅約千餘行，卻完整展現了現代作業系統的核心設計哲學：**分層抽象（Layered Abstraction）**。透過直接操作記憶體映射（Memory-Mapped I/O）與底層 RAM 陣列，它成功將冰冷的 16 位元邏輯閘電路，轉化為具備動態記憶體管理、2D 繪圖能力與人機互動介面的完整計算機系統。