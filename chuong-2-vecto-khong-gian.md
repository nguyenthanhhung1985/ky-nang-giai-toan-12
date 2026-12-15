# 📘 Chương II: Vectơ và Hệ trục tọa độ trong không gian (Toán 12)

> **Cách tự ôn:** Đọc quy trình & 3 bẫy sai $\rightarrow$ Tự vẽ nháp hoặc viết tọa độ ra giấy $\rightarrow$ Mới bấm mở **Gợi ý & Đáp số** để tự kiểm tra.

---

## 🔹 Kỹ năng 01: Phép toán Vectơ, Quy tắc hình hộp & Tích vô hướng

### 1. Quy trình giải chuẩn 3 bước
- **Bước 1 (Đưa về chung gốc hoặc 3 cạnh xuất phát từ 1 đỉnh):** Để tính góc $(\vec{u}, \vec{v})$ hoặc dùng quy tắc cộng, luôn tịnh tiến các vectơ về **cùng điểm đầu** (hoặc nối đuôi theo quy tắc 3 điểm $\vec{AB} + \vec{BC} = \vec{AC}$).
- **Bước 2 (Áp dụng Quy tắc hình hộp):** Với hình hộp $ABCD.A'B'C'D'$, ba vectơ xuất phát từ đỉnh $A$ thỏa mãn:
  $$\vec{AB} + \vec{AD} + \vec{AA'} = \vec{AC'}$$
- **Bước 3 (Tính tích vô hướng):** $\vec{u} \cdot \vec{v} = |\vec{u}| \cdot |\vec{v}| \cdot \cos(\vec{u}, \vec{v})$.

*Ví dụ nhanh:* Hình lập phương $ABCD.A'B'C'D'$ cạnh $a$ có $\vec{AB} + \vec{AD} + \vec{AA'} = \vec{AC'}$, nên $|\vec{AB} + \vec{AD} + \vec{AA'}| = AC' = a\sqrt{3}$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm góc giữa hai vectơ chưa chung gốc:** Trong tam giác đều $ABC$ có $\widehat{ABC} = 60^\circ$, nhưng góc $\overrightarrow{AB}, \overrightarrow{BC}) = 180^\circ - 60^\circ = 120^\circ$ (vì điểm $B$ là ngọn của $\overrightarrow{AB}$ và là gốc của $\overrightarrow{BC}$).
2. **Quên dấu âm của tích vô hướng:** Khi góc giữa hai vectơ là góc tù ($90^\circ < \alpha \le 180^\circ$) thì $\cos\alpha < 0 \Rightarrow \vec{u} \cdot \vec{v} < 0$.
3. **Dùng sai quy tắc hình hộp:** Chỉ cộng 3 cạnh chung 1 đỉnh $A$ ($\overrightarrow{AB} + \overrightarrow{AD} + \overrightarrow{AA'}$); nếu đề đổi chiều một vectơ thành $\overrightarrow{DA}$ hoặc $\overrightarrow{A'A}$ thì phải đổi dấu trước khi cộng.

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1:** Cho tứ diện đều $ABCD$ có cạnh bằng $4$. Tính giá trị của tích vô hướng $\overrightarrow{AB} \cdot \overrightarrow{BC}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Hai vectơ $\overrightarrow{AB}$ và $ \overrightarrow{BC}$ chưa chung gốc. Dựng vectơ đối hoặc đưa về chung gốc $B$: $\overrightarrow{AB},\overrightarrow{BC}) = 180^\circ - \widehat{ABC} = 180^\circ - 60^\circ = 120^\circ$.
- $\overrightarrow{AB} \cdot \overrightarrow{BC} = 4 \cdot 4 \cdot \cos 120^\circ = 16 \cdot \left(-\dfrac{1}{2}\right) = -8$.
- **Đáp số:** `-8` *(Bẫy: lấy $\cos 60^\circ$ sẽ ra nhầm `8`).*

</details>

**Bài 1.2:** Cho hình hộp chữ nhật $ABCD.A'B'C'D'$ có $AB = 2$, $AD = 3$, $AA' = 6$. Tính độ dài của vectơ $\vec{u} = \overrightarrow{AB} + \overrightarrow{AD} + \overrightarrow{AA'}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Theo quy tắc hình hộp: $\vec{u} = \overrightarrow{AB} + \overrightarrow{AD} + \overrightarrow{AA'} = \overrightarrow{AC'}$.
- Vì $ABCD.A'B'C'D'$ là hình hộp chữ nhật nên $|\overrightarrow{AC'}| = \sqrt{AB^2 + AD^2 + AA'^2} = \sqrt{2^2 + 3^2 + 6^2} = \sqrt{49} = 7$.
- **Đáp số:** `7`

</details>

---

## 🔹 Kỹ năng 02: Hệ trục tọa độ $Oxyz$ & Biểu thức tọa độ

### 1. Quy trình nhớ nhanh công thức
- **Tọa độ vectơ & Độ dài:** Với $A(x_A; y_A; z_A)$ và $B(x_B; y_B; z_B)$ thì $\overrightarrow{AB} = (x_B - x_A;\; y_B - y_A;\; z_B - z_A)$ (**sau trừ trước**).
- **Hình chiếu vuông góc của $M(a; b; c)$:** **"Chiếu lên cái nào, giữ nguyên cái đó, phần thiếu cho bằng $0$"**.
  + Lên trục $Ox$: $(a; 0; 0)$.
  + Lên mặt phẳng $(Oxz)$: $(a; 0; c)$.
  *(Mẹo điểm đối xứng: giữ nguyên phần đó, **đổi dấu** phần bằng $0$ — ví dụ đối xứng qua $(Oxz)$ là $(a; -b; c)$).*
- **Góc giữa hai vectơ $\vec{u} = (x_1; y_1; z_1)$ và $\vec{v} = (x_2; y_2; z_2)$:**
  $$\cos(\vec{u}, \vec{v}) = \frac{x_1x_2 + y_1y_2 + z_1z_2}{\sqrt{x_1^2+y_1^2+z_1^2} \cdot \sqrt{x_2^2+y_2^2+z_2^2}}$$

### 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm thứ tự đỉnh hình bình hành $ABCD$:** Hình bình hành $ABCD$ ứng với $\overrightarrow{AB} = \overrightarrow{DC} \Leftrightarrow D = A + C - B$ (nhiều em nhớ nhầm thành $A + B - C$ là sai thứ tự đỉnh thành $ABDC$).
2. **Đảo ngược quy tắc hình chiếu:** Chiếu lên mặt phẳng $(Oxy)$ lại giữ $z$ cho $x=y=0$ là **SAI** $\rightarrow$ trên $(Oxy)$ chỉ có $x, y$ nên phải cho $z = 0$.
3. **Tính ngược vectơ:** Khi đề hỏi $\cos(\overrightarrow{BA}, \overrightarrow{AC})$ lại đi tính $\overrightarrow{AB}$ và $\overrightarrow{AC}$ làm dấu của $\cos$ bị ngược ($60^\circ$ thành $120^\circ$ hoặc ngược lại).

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1:** Trong không gian $Oxyz$, cho ba điểm $A(1; -2; 3)$, $B(4; 0; -1)$, $C(2; 5; 2)$. Gọi $D$ là đỉnh thứ tư của hình bình hành $ABCD$, và $M(x_M; y_M; z_M)$ là hình chiếu vuông góc của điểm $D$ lên mặt phẳng $(Oxz)$. Tính $x_M + y_M + z_M$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Vì $ABCD$ là hình bình hành nên $ \overrightarrow{AB} = \overrightarrow{DC} \Rightarrow D = A + C - B = (1+2-4;\; -2+5-0;\; 3+2-(-1)) = (-1;\; 3;\; 6)$.
- Chiếu $D(-1; 3; 6)$ lên mặt phẳng $(Oxz)$ (cho $y = 0$): $M(-1; 0; 6)$.
- Tổng $x_M + y_M + z_M = -1 + 0 + 6 = 5$.
- **Đáp số:** `5`

</details>

**Bài 2.2:** Trong không gian $Oxyz$, cho ba điểm $A(1; 0; 2)$, $B(2; 1; 2)$, $C(2; 0; 3)$. Tính số đo góc giữa hai vectơ $\vec{BA}$ và $\vec{AC}$ (đơn vị: độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Tính cẩn thận đúng thứ tự: $\vec{BA} = A - B = (-1; -1; 0)$ và $\vec{AC} = C - A = (1; 0; 1)$.
- $\cos(\vec{BA}, \vec{AC}) = \frac{(-1)\cdot 1 + (-1)\cdot 0 + 0\cdot 1}{\sqrt{(-1)^2+(-1)^2+0^2} \cdot \sqrt{1^2+0^2+1^2}} = \frac{-1}{\sqrt{2}\cdot\sqrt{2}} = -\frac{1}{2}$.
- Suy ra góc $(\vec{BA}, \vec{AC}) = 120^\circ$.
- **Đáp số:** `120` *(Bẫy: nếu tính nhầm $\vec{AB}$ thay vì $\vec{BA}$ sẽ ra `60`).*

</details>

---

## 🔹 Kỹ năng 03: Gắn hệ trục tọa độ $Oxyz$ vào bài toán thực tế

### 1. Quy trình giải chuẩn 4 bước
- **Bước 1 (Chọn hệ trục thuận tiện nhất):** Thường đặt gốc $O$ tại một góc sàn nhà, góc sân, hoặc chân cột thẳng đứng sao cho toàn bộ vật thể nằm ở vùng tọa độ dương ($x \ge 0, y \ge 0, z \ge 0$).
- **Bước 2 (Ghi rõ vai trò từng trục):** Đọc kỹ đề để gán đúng $Ox$ (dài/Đông-Tây), $Oy$ (rộng/Nam-Bắc), $Oz$ (chiều cao thẳng đứng).
- **Bước 3 (Xác định tọa độ các điểm mốc):** Biểu diễn vị trí ban đầu, vị trí sau thời gian $t$ (theo công thức chuyển động thẳng đều $\vec{AM} = \frac{t}{T}\vec{AB}$), hoặc vị trí vật treo cách trần/tường.
- **Bước 4 (Áp dụng công thức tọa độ & Kiểm tra đơn vị):** Tính khoảng cách, góc hoặc tọa độ trung điểm, kiểm tra làm tròn đúng yêu cầu đề.

### 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm chiều cao tính từ sàn vs tính từ trần:** Phòng cao $4\text{ m}$, quạt treo **cách mặt trần** $0{,}5\text{ m}$ thì cao độ là $z = 4 - 0{,}5 = 3{,}5\text{ m}$ (rất nhiều em ghi nhầm $z = 0{,}5$).
2. **Tráo thứ tự $(x; y; z)$:** Quên xem trục nào gắn với chiều dài, trục nào gắn với chiều rộng.
3. **Sai tỷ lệ thời gian chuyển động:** Vật đi hết đoạn $AB$ mất $10\text{ s}$, sau $6\text{ s}$ thì đi được $\frac{6}{10} = \frac{3}{5}$ đoạn $\vec{AB}$ (nhiều em lấy nhầm $M = A + 6\vec{AB}$).

### 3. Bài tập tự luyện (Kỹ năng 03)
**Bài 3.1:** Một căn phòng hình hộp chữ nhật dài $8\text{ m}$, rộng $6\text{ m}$, cao $4\text{ m}$. Chọn hệ trục $Oxyz$ sao cho $O$ trùng một góc sàn nhà, tia $Ox$ dọc theo chiều dài, tia $Oy$ dọc theo chiều rộng và tia $Oz$ thẳng đứng hướng lên (đơn vị: mét). Một chiếc quạt trần treo chính giữa trần nhà và cách mặt trần $0{,}5\text{ m}$; một ổ cắm điện gắn trên bức tường thuộc mặt phẳng $(Oxz)$, cách cạnh thẳng đứng $Oz$ một khoảng $1\text{ m}$ và cách sàn nhà $0{,}5\text{ m}$. Tính khoảng cách từ ổ cắm điện đến tâm chiếc quạt trần (làm tròn kết quả đến hàng phần mười, đơn vị mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 3.1</summary>

- Chính giữa trần nhà có $x = \frac{8}{2} = 4$, $y = \frac{6}{2} = 3$, trần cao $4\text{ m}$ và quạt cách trần $0{,}5\text{ m}$ $\Rightarrow$ tâm quạt $Q(4; 3; 3{,}5)$.
- Ổ cắm nằm trên mặt phẳng $(Oxz)$ nên $y = 0$; cách $Oz$ khoảng $1\text{ m}$ nên $x = 1$; cách sàn $0{,}5\text{ m}$ nên $z = 0{,}5$ $\Rightarrow P(1; 0; 0{,}5)$.
- Khoảng cách $PQ = \sqrt{(4-1)^2 + (3-0)^2 + (3{,}5-0{,}5)^2} = \sqrt{9 + 9 + 9} = \sqrt{27} \approx 5{,}196...$
- Làm tròn đến hàng phần mười: **Đáp số:** `5,2`

</details>

**Bài 3.2:** Trong không gian $Oxyz$ (đơn vị: mét), hai chiếc flycam đang bay trên sân trường. Chiếc thứ nhất bay thẳng đều từ điểm $A(10; 20; 15)$ đến điểm $B(40; 60; 15)$ trong thời gian $10$ giây. Chiếc thứ hai đang giữ nguyên vị trí tại điểm $C(25; 40; 27)$. Tính khoảng cách giữa hai chiếc flycam tại thời điểm sau khi chiếc thứ nhất xuất phát từ $A$ được $6$ giây (đơn vị: mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 3.2</summary>

- Sau $6$ giây trên tổng thời gian $10$ giây, chiếc thứ nhất đến vị trí $M$ thỏa mãn $\vec{AM} = \frac{6}{10}\vec{AB} = \frac{3}{5}\vec{AB}$.
- Có $\vec{AB} = (30; 40; 0) \Rightarrow \vec{AM} = (18; 24; 0) \Rightarrow M(10+18;\; 20+24;\; 15+0) = (28; 44; 15)$.
- Khoảng cách giữa hai flycam lúc này là $MC = \sqrt{(25-28)^2 + (40-44)^2 + (27-15)^2} = \sqrt{(-3)^2 + (-4)^2 + 12^2} = \sqrt{169} = 13$.
- **Đáp số:** `13`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho cả Chương II (Copy dán vào ChatGPT / Gemini)
Nếu bị kẹt ở bất kỳ bài nào thuộc Chương II, bấm **Copy** khung dưới đây dán vào AI kèm phần bài em đang nháp dở:

```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Chương II (Vectơ không gian, Quy tắc hình hộp, Hệ trục tọa độ Oxyz và bài toán thực tế).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi đề và phần bài nháp, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi các lỗi hay sai: đưa vectơ về chung gốc chưa, thứ tự đỉnh hình bình hành (A+C-B), quy tắc hình chiếu, tính tọa độ sau trừ trước, hay đặt nhầm cao độ từ trần/sàn. Chỉ ra lỗi sai đầu tiên và gợi ý ngắn 1 bước để tôi tự tính tiếp.
3. Khi tôi ra đáp số đúng, hãy ra thêm 1 bài đổi số liệu để tôi tự luyện lại.
```
