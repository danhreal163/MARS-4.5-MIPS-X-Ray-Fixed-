# MARS 4.5 (MIPS X-Ray Fixed)

MARS (MIPS Assembler and Runtime Simulator) 4.5 là môi trường lập trình và mô phỏng hợp ngữ MIPS phục vụ học tập cùng giáo trình *Computer Organization and Design* (Patterson & Hennessy), được phát triển bởi **Pete Sanderson** và **Kenneth Vollmar**.

Phiên bản trong kho này giữ nguyên toàn bộ lõi mô phỏng MARS 4.5 và **khắc phục các lỗi sai về đường dữ liệu (datapath), tín hiệu điều khiển qua MUX, màu đường dây, hiển thị giải mã lệnh và biên dịch trong công cụ MIPS X-Ray**.

---

## Các lỗi trong MIPS X-Ray gốc và cách khắc phục

### 1. Lỗi nối chéo dây điều khiển Branch MUX và Jump MUX (`images/datapath.png` & `MipsXRayOpcode.xml`)
- **Lỗi gốc:** Trên ảnh nền datapath, dây ra từ cổng `AND (Branch & Zero)` bị nối chéo sang **MUX phải (Jump MUX)**, trong khi dây điều khiển `Jump` từ khối `CONTROL` lại nối vào **MUX trái (Branch MUX)**.
- **Cách sửa:**
  - Vẽ lại 2 đường dây điều khiển trên `images/datapath.png` để không còn nối chéo: cổng `AND (Branch & Zero)` nối vào **Branch MUX** (MUX trái tại `x = 780`), còn tín hiệu `Jump` từ `CONTROL` nối vào **Jump MUX** (MUX phải tại `x = 823`).
  - Cập nhật lại tọa độ các vertex `46`, `84`, `85`, `86` trong `MipsXRayOpcode.xml` cho khớp với sơ đồ dây mới.

### 2. Lỗi tín hiệu điều khiển & đường màu qua 5 bộ MUX (`MipsXRayOpcode.xml`)

| Thành phần / Nhóm lệnh | Lỗi ở bản MARS 4.5 gốc | Cách đã sửa |
|---|---|---|
| **`ALUSrc` (`51, 59`)** | Luôn ở trạng thái xám (Inactive) cho mọi lệnh dù lệnh I-type, LOAD, STORE dùng ngõ vào `Sign Extend`. | Bật **đỏ** cho **I-type, LOAD, STORE**; giữ **xám** cho **R-type, BRANCH, JUMP**. |
| **`MemtoReg` (`48, 58`)** | Luôn ở trạng thái xám ngay cả khi chạy lệnh `lw`. | Bật **đỏ** cho **LOAD** (`lw`) để chọn dữ liệu đọc từ `DATA MEMORY` về `REGISTERS`. |
| **I-type (`addi`, `ori`, `lui`, ...)** | Bật nhầm `RegDst` màu đỏ khiến MUX chọn nhánh `[15:11]` (màu cam) thay vì `rt`. | Tắt **`RegDst` xám**, cho ngõ ra `Write Register` (`56`) đi đúng nhánh **`rt` (`[20:16]`, xanh dương)** qua `27, 28`. |
| **STORE (`sw`) & R-type (`add`, `sub`)** | Đường `Read Data 2` → `DATA MEMORY Write Data` (`68–71`) bị đảo ngược: R-type sáng vàng, còn STORE lại tắt xám. | Sửa lại đúng: **STORE** sáng **vàng** tới `Write Data` của `DATA MEMORY`; **R-type** tắt **xám** đường vào `DATA MEMORY`. |
| **BRANCH (`beq`, `bne`)** | ALU nhận nhầm ngõ vào 2 từ `Sign Extend` (màu nâu) thay vì `Read Data 2` (màu vàng); tín hiệu `ALUOp` (`50, 60`) bị tắt xám. | Cho `Read Data 2` (**vàng**) qua `ALUSrc` MUX vào ALU, bật **`ALUOp` đỏ**, cổng `AND (Branch & Zero)` điều khiển **Branch MUX (trái)**. |
| **JUMP (`j`)** | Không bật tín hiệu `Jump` và đường hồi tiếp về `PC` tô nhầm màu Branch (cam nhạt). | Bật **`Jump` đỏ** (`46, 86`) điều khiển **Jump MUX (phải)**, đường hồi tiếp về `PC` (`88–92`) tô màu **vàng đậm (`Jump Target`)**. |
| **Hồi tiếp `PC` (`87, 88–92`)** | R-type, I-type, LOAD, STORE tô nhầm màu Jump (vàng đậm) về `PC`, ngõ ra Branch MUX tô nhầm màu Branch. | Đổi về màu **`PC+4` (vàng nhạt)** cho R-type, I-type, LOAD, STORE. |
| **Đường không dùng** | Nhánh `Shift Left 2 / ADD2` của Jump/Branch và dây `funct[5:0]` sáng màu ở cả các lệnh không dùng tới; lệch màu dây `Sign Extend`. | Tắt **xám** các nhánh không dùng theo từng loại lệnh; chỉ bật dây `funct[5:0]` (`33, 34`) ở R-type; đồng bộ màu nhánh `Sign Extend` (`20, 22`). |

### 3. Lỗi giải mã hiển thị, animation chữ & biên dịch Java (`mars/tools/MipsXray.java`)
- **Lỗi gốc:**
  - `lw` và `sw` hiển thị sai địa chỉ thành `M[ $zero + <26-bit> ]` do lấy nhầm vùng bit `[16:21]` và `[6:32]`.
  - Lệnh **R-type** hiển thị sai thứ tự toán hạng (`rs rd rt` thay vì `rd rs rt`).
  - Lệnh **BRANCH** vẽ dư nhãn `"opcode"` tại `(25, 440)` đè lên chữ `"Control Signals"`, đảo thứ tự `rt rs`, và tô sai màu `Immediate` (cyan thay vì cam).
  - Giá trị tức thời (immediate) 16-bit luôn đọc theo kiểu không dấu (số âm `-4` bị hiện thành `65532`).
  - Lệnh **JUMP** căn lệch vị trí mnemonic; animation chữ `"WRITING"` chỉ hiện ở lệnh `LOAD` mà bỏ sót `R-type` và `I-type`; không có hàm bảo vệ khi tra bảng bị `null`.
  - Lệnh **BRANCH** (`beq`, `bne`, `blez`, `bgtz`) ở bản gốc luôn tô cố định theo nhánh nhảy ngay cả khi điều kiện sai.
  - Chuỗi tác giả ở dòng 133 chứa ký tự UTF-8 có dấu gây lỗi biên dịch trên Windows nếu không truyền `-encoding UTF-8`.
- **Cách sửa:**
  - Sửa `setUpInstructionInfo()` hiển thị đúng thứ tự: **R-type** (`mnemonic rd rs rt`), **LOAD/STORE** (`rt M[ rs + signed_imm16 ]`), **BRANCH** (`rs rt signed_imm16`), **I-type** (`rt rs imm`, tự động dùng không dấu cho `andi`/`ori`/`xori`/`lui` và có dấu cho nhóm còn lại), **JUMP** (căn trái `x = 25`).
  - Xóa nhãn `"opcode"` vẽ trùng tọa độ trên **BRANCH** và đổi màu chữ `Immediate` sang cam (`orange1`).
  - Bổ sung `evaluateBranchTaken()` đọc giá trị thanh ghi thực tế từ `RegisterFile` để chọn động đường qua **Branch MUX**: khi điều kiện nhánh **đúng** thì tô màu cam nhạt về `PC` (`PC+4+offset`, hiện `PC+OFFSET`); khi điều kiện **sai** (ví dụ `bne $s3, $s4` với `$s3 == $s4`) thì tắt xám tín hiệu điều kiện `Zero`/`AND` và cho `PC+4` (vàng nhạt) đi qua Branch MUX về `PC` (hiện `PC+4`).
  - Bổ sung `safeLookup()` và `parseBinToSignedInt()`.
  - Viết lại `printTextDtoU()` để hiển thị đúng `READING`, `ALUVALUE`, `CP+4` (`PC+4` / `PC+OFFSET` / `JUMP`), và `WRITING` (bật cho cả `R-type`, `I-type`, `LOAD`).
  - Chuyển các ký tự có dấu sang Unicode escape thuần ASCII (`\uXXXX`) và biên dịch lại `Mars.jar` bằng **JDK 8**.

---

## Cách sử dụng và kiểm tra

### Chạy trực tiếp
Yêu cầu máy đã cài Java (JRE/JDK 8 trở lên):
```bat
java -jar Mars.jar
```
Mở công cụ kiểm tra datapath:
1. Vào menu **`Tools -> MIPS X-Ray`**, bấm **`Connect to MIPS`**.
2. Nạp/soạn chương trình MIPS mẫu (gồm `addi`, `add`, `sw`, `lw`, `beq`/`bne`, `j`).
3. Bấm **`Assemble` (`F3`)**, sau đó bấm **`Step` (`F7`)** từng bước để quan sát đường dữ liệu và tín hiệu MUX.

### Biên dịch lại từ mã nguồn (nếu chỉnh sửa thêm)
- Với **JDK 8**:
  ```bat
  javac mars\tools\MipsXray.java
  ```
- Với **JDK 11 trở lên** (giữ tương thích JRE 8):
  ```bat
  javac --release 8 mars\tools\MipsXray.java
  ```
- Đóng gói lại `Mars.jar`:
  ```bat
  CreateMarsJar.bat
  ```

---

## Giới hạn hiện tại
- Các lệnh `jr` / `jal` dùng chung bảng màu của nhóm `R-type` / `J-type` theo 6 bit opcode.
- Các cửa sổ chi tiết từng khối con (`registerDatapath.xml`, `controlDatapath.xml`, `ALUcontrolDatapath.xml`) giữ nguyên như bản MARS 4.5 gốc.

---

## Bản quyền
Phát hành theo **MIT License** — xem chi tiết tại [MARSlicense.txt](MARSlicense.txt).
Tác giả gốc: Pete Sanderson (`psanderson@otterbein.edu`) và Kenneth Vollmar (`kenvollmar@missouristate.edu`).
