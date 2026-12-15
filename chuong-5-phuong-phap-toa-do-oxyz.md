# 📘 Chương V: Phương pháp tọa độ trong không gian $Oxyz$ (Toán 12)

> **Cách tự ôn:** Chú ý dấu của tọa độ khi đọc từ phương trình chính tắc, phân biệt công thức **$\sin$** và **$\cos$** khi tính góc, và nhớ chia cho **$-2$** khi tìm tâm mặt cầu. Tự nháp trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Mặt phẳng, Đường thẳng & Khoảng cách (Bài 14 & 15)

### 1. Quy trình & Công thức cốt lõi
- **Mặt phẳng $(P)$:** $Ax + By + Cz + D = 0$ có vectơ pháp tuyến (VTPT) $\vec{n} = (A; B; C)$.
  + *Mặt phẳng theo đoạn chắn* đi qua $A(a;0;0)$, $B(0;b;0)$, $C(0;0;c)$ ($a,b,c \ne 0$):
    $$\dfrac{x}{a} + \dfrac{y}{b} + \dfrac{z}{c} = 1$$
  + *Khoảng cách* từ $M(x_0; y_0; z_0)$ đến $(P)$:
    $$d(M, (P)) = \dfrac{|Ax_0 + By_0 + Cz_0 + D|}{\sqrt{A^2 + B^2 + C^2}}$$
- **Đường thẳng $\Delta$** đi qua $M_0(x_0; y_0; z_0)$ và có vectơ chỉ phương (VTCP) $\vec{u} = (a; b; c)$:
  + *Tham số:* $\begin{cases} x = x_0 + at \\ y = y_0 + bt \\ z = z_0 + ct \end{cases}$ $\quad$ | $\quad$ *Chính tắc ($abc \ne 0$):* $\dfrac{x - x_0}{a} = \dfrac{y - y_0}{b} = \dfrac{z - z_0}{c}$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Đọc nhầm VTCP khi đề viết ngược dấu `2 - y` hoặc `1 - 2x`:** Trong $\dfrac{x - 1}{2} = \dfrac{2 - y}{1} = \dfrac{z + 3}{3}$, phải đổi dấu $\dfrac{2 - y}{1} = \dfrac{y - 2}{-1}$ nên đi qua $(1; 2; -3)$ và VTCP $\vec{u} = (2; -1; 3)$ (**không** phải $(2; 1; 3)$!).
2. **Nhầm phương trình đoạn chắn thiếu số `1` ở vế phải:** Nhiều em viết $\dfrac{x}{a} + \dfrac{y}{b} + \dfrac{z}{c} = 0$ là **SAI**.
3. **Tính khoảng cách giữa hai mặt phẳng song song thiếu bước quy đồng hệ số:** Để dùng $\dfrac{|D_1 - D_2|}{\sqrt{A^2+B^2+C^2}}$, hai mặt phẳng $(P)$ và $(Q)$ bắt buộc phải có **cùng bộ $(A; B; C)$** giống hệt nhau!

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Mặt phẳng đoạn chắn & Khoảng cách):** Trong không gian $Oxyz$, viết phương trình mặt phẳng $(P)$ đi qua ba điểm $A(3; 0; 0)$, $B(0; -2; 0)$, $C(0; 0; 1)$. Tính khoảng cách từ điểm $M(3; -3; 2)$ đến mặt phẳng $(P)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Phương trình đoạn chắn của $(P)$: $\dfrac{x}{3} + \dfrac{y}{-2} + \dfrac{z}{1} = 1$.
- Quy đồng khử mẫu (nhân cả hai vế với $6$): $2x - 3y + 6z = 6 \Leftrightarrow 2x - 3y + 6z - 6 = 0$.
- Khoảng cách từ $M(3; -3; 2)$ đến $(P)$:
  $$d(M, (P)) = \dfrac{|2\cdot 3 - 3\cdot (-3) + 6\cdot 2 - 6|}{\sqrt{2^2 + (-3)^2 + 6^2}} = \dfrac{|6 + 9 + 12 - 6|}{\sqrt{49}} = \dfrac{21}{7} = 3$$
- **Đáp số:** `3`

</details>

**Bài 1.2 (Bẫy dấu phương trình chính tắc):** Trong không gian $Oxyz$, cho đường thẳng $\Delta: \dfrac{x - 1}{2} = \dfrac{2 - y}{1} = \dfrac{z + 3}{3}$ cắt mặt phẳng $(Oxy)$ tại điểm $N(a; b; c)$. Tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Mặt phẳng $(Oxy)$ có phương trình $z = 0 \Rightarrow c = 0$.
- Thay $z = 0$ vào phương trình của $\Delta$:
  $$\dfrac{x - 1}{2} = \dfrac{2 - y}{1} = \frac{0 + 3}{3} = 1$$
- Suy ra $\dfrac{x - 1}{2} = 1 \Leftrightarrow x = 3$, và $\dfrac{2 - y}{1} = 1 \Leftrightarrow y = 1$. Vậy $N(3; 1; 0)$.
- Tổng $a + b = 3 + 1 = 4$.
- **Đáp số:** `4` *(Bẫy: nếu chuyển thành tham số bị nhầm dấu $y = 2 + t$ thay vì $y = 2 - t$ sẽ ra sai).*

</details>

---

## 🔹 Kỹ năng 02: Công thức tính Góc trong không gian (Bài 16)

### 1. Bảng phân biệt công thức tính góc (Luôn nằm trong $[0^\circ; 90^\circ]$)
- **Góc giữa hai đường thẳng** $\Delta_1, \Delta_2$ (VTCP $\vec{u}_1, \vec{u}_2$):
  $$\cos(\Delta_1, \Delta_2) = \frac{|\vec{u}_1 \cdot \vec{u}_2|}{|\vec{u}_1| \cdot |\vec{u}_2|}$$
- **Góc giữa hai mặt phẳng** $(P), (Q)$ (VTPT $\vec{n}_1, \vec{n}_2$):
  $$\cos((P), (Q)) = \dfrac{|\vec{n}_1 \cdot \vec{n}_2|}{|\vec{n}_1| \cdot |\vec{n}_2|}$$
- **Góc giữa đường thẳng $\Delta$ (VTCP $\vec{u}$) và mặt phẳng $(P)$ (VTPT $\vec{n}$):** Dùng **$\sin$**!
  $$\sin(\Delta, (P)) = \dfrac{|\vec{u} \cdot \vec{n}|}{|\vec{u}| \cdot |\vec{n}|}$$

*Mẹo nhớ vĩnh viễn:* **"Cùng loại dùng COS (đường–đường, mặt–mặt); Khác loại dùng SIN (đường–mặt)"** — và **LUÔN CÓ TRỊ TUYỆT ĐỐI** trên tử số!

### 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm $\sin$ thành $\cos$ ở góc giữa đường thẳng và mặt phẳng:** Tính ra $\dfrac{1}{2}$ nhưng bấm $\arccos(\frac{1}{2}) = 60^\circ$ thay vì $\arcsin(\frac{1}{2}) = 30^\circ$!
2. **Quên dấu giá trị tuyệt đối ở tử số:** Tích vô hướng $\vec{n}_1 \cdot \vec{n}_2$ ra số âm mà quên lấy trị tuyệt đối nên bấm máy ra góc tù ($120^\circ$, $135^\circ$) — trong khi góc giữa 2 đường/2 mặt/đường-mặt không bao giờ vượt quá $90^\circ$.
3. **Bẫy chế độ máy tính `Radian` vs `Degree`:** Đề hỏi đơn vị *độ* nhưng máy tính đang để chữ `R` nên kết quả hiện số lẻ thập phân.

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Bẫy đường – mặt dùng $\sin$):** Trong không gian $Oxyz$, cho đường thẳng $d: \dfrac{x - 1}{1} = \dfrac{y + 2}{1} = \dfrac{z - 3}{2}$ và mặt phẳng $(P): 2x - y + z - 5 = 0$. Tính số đo góc giữa đường thẳng $d$ và mặt phẳng $(P)$ (đơn vị: độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- VTCP của $d$ là $\vec{u} = (1; 1; 2)$; VTPT của $(P)$ là $\vec{n} = (2; -1; 1)$.
- Vì là góc giữa **đường và mặt** nên dùng **$\sin$**:
  $$\sin(d, (P)) = \dfrac{|\vec{u} \cdot \vec{n}|}{|\vec{u}| \cdot |\vec{n}|} = \dfrac{|1\cdot 2 + 1\cdot (-1) + 2\cdot 1|}{\sqrt{1^2+1^2+2^2} \cdot \sqrt{2^2+(-1)^2+1^2}} = \dfrac{|3|}{\sqrt{6}\cdot\sqrt{6}} = \frac{3}{6} = \dfrac{1}{2}$$
- Suy ra $(d, (P)) = 30^\circ$.
- **Đáp số:** `30` *(Bẫy: dùng nhầm $\cos$ sẽ ra sai thành `60`).*

</details>

**Bài 2.2 (Bẫy trị tuyệt đối giữa 2 mặt phẳng):** Trong không gian $Oxyz$, cho hai mặt phẳng $(P): x + y - 2z + 1 = 0$ và $(Q): -2x + y + z - 4 = 0$. Tính số đo góc giữa hai mặt phẳng $(P)$ và $(Q)$ (đơn vị: độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- VTPT lần lượt là $\vec{n}_1 = (1; 1; -2)$ và $\vec{n}_2 = (-2; 1; 1)$.
- Vì là góc giữa **hai mặt phẳng** nên dùng **$\cos$** kèm dấu **trị tuyệt đối**:
  $$\cos((P), (Q)) = \dfrac{|1\cdot(-2) + 1\cdot 1 + (-2)\cdot 1|}{\sqrt{1^2+1^2+(-2)^2} \cdot \sqrt{(-2)^2+1^2+1^2}} = \dfrac{|-3|}{\sqrt{6}\cdot\sqrt{6}} = \dfrac{3}{6} = \dfrac{1}{2}$$
- Suy ra $((P), (Q)) = 60^\circ$.
- **Đáp số:** `60` *(Bẫy: quên dấu trị tuyệt đối để $-\dfrac{1}{2}$ sẽ ra góc tù `120` là sai).*

</details>

---

## 🔹 Kỹ năng 03: Phương trình Mặt cầu & Tiếp xúc (Bài 17)

### 1. Hai dạng phương trình Mặt cầu cần thuộc
- **Dạng 1 (Chính tắc):** $(x - a)^2 + (y - b)^2 + (z - c)^2 = R^2$ $\Rightarrow$ Tâm $I(a; b; c)$, bán kính $R$ (chú ý lấy **ngược dấu** trong ngoặc và **lấy căn** vế phải!).
- **Dạng 2 (Khai triển):** $x^2 + y^2 + z^2 - 2ax - 2by - 2cz + d = 0$:
  + Lấy các hệ số trước $x, y, z$ **chia cho $-2$** để được tâm $I(a; b; c)$.
  + Điều kiện tồn tại mặt cầu: $a^2 + b^2 + c^2 - d > 0$.
  + Bán kính: $R = \sqrt{a^2 + b^2 + c^2 - d}$.
- **Điều kiện tiếp xúc mặt phẳng $(P)$:** Mặt cầu tâm $I$, bán kính $R$ tiếp xúc với $(P) \Leftrightarrow d(I, (P)) = R$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên chia $-2$ hoặc chia sai dấu khi đọc tâm từ dạng khai triển:** Thấy $-4x + 6y - 2z$ lại đọc nhầm tâm là $(-4; 6; -2)$ hoặc $(4; -6; 2)$.
2. **Đổi nhầm dấu $+d$ thành $-d$ trong công thức $R = \sqrt{a^2 + b^2 + c^2 - d}$:** Khi tìm tham số $m$ ở vị trí $+m$, học sinh hay viết nhầm $\sqrt{a^2 + b^2 + c^2 + m}$.
3. **Quên bình phương bán kính $R$ ở vế phải phương trình mặt cầu:** Tính ra $R = 4$ nhưng lúc viết $(x-a)^2+(y-b)^2+(z-c)^2 = 4$ (đúng phải là $4^2 = 16$).

### 3. Bài tập tự luyện (Kỹ năng 03)
**Bài 3.1 (Dạng khai triển tìm $m$):** Trong không gian $Oxyz$, cho mặt cầu $(S): x^2 + y^2 + z^2 - 4x + 6y - 2z + m = 0$. Biết bán kính của mặt cầu $(S)$ bằng $5$, tìm giá trị của tham số $m$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 3.1</summary>

- Chia các hệ số của $x, y, z$ cho $-2$ ta được tâm $I(2; -3; 1)$ và $d = m$.
- Áp dụng công thức bán kính:
  $$R = \sqrt{2^2 + (-3)^2 + 1^2 - m} = \sqrt{14 - m}$$
- Theo giả thiết: $\sqrt{14 - m} = 5 \Leftrightarrow 14 - m = 25 \Leftrightarrow m = -11$.
- **Đáp số:** `-11` *(Bẫy: viết nhầm $+m$ trong căn sẽ ra sai thành `11`).*

</details>

**Bài 3.2 (Mặt cầu tiếp xúc mặt phẳng):** Trong không gian $Oxyz$, mặt cầu $(S)$ có tâm $I(1; -2; 3)$ và tiếp xúc với mặt phẳng $(P): 2x - 2y + z + 3 = 0$. Biết phương trình của $(S)$ có dạng $(x - a)^2 + (y - b)^2 + (z - c)^2 = R^2$. Tính giá trị biểu thức $T = a + b + c + R^2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 3.2</summary>

- Vì mặt cầu $(S)$ tiếp xúc với $(P)$ nên bán kính bằng khoảng cách từ tâm $I$ đến $(P)$:
  $$R = d(I, (P)) = \dfrac{|2\cdot 1 - 2\cdot(-2) + 3 + 3|}{\sqrt{2^2 + (-2)^2 + 1^2}} = \dfrac{|2 + 4 + 3 + 3|}{3} = \dfrac{12}{3} = 4$$
- Mặt cầu có tâm $I(1; -2; 3)$ nên $a = 1$, $b = -2$, $c = 3$, và $R^2 = 4^2 = 16$.
- Vậy $T = 1 + (-2) + 3 + 16 = 18$.
- **Đáp số:** `18` *(Bẫy: quên bình phương $R$ sẽ ra sai thành `6`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho cả Chương V (Copy dán vào ChatGPT / Gemini)
Nếu bị kẹt ở bất kỳ bài nào thuộc Chương V ($Oxyz$), bấm **Copy** khung dưới đây dán vào AI kèm đề bài và bước nháp của em:

```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Chương V (Phương pháp tọa độ trong không gian Oxyz).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi đề và phần bài nháp, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi các lỗi hay sai: đọc sai dấu VTCP từ dạng (2-y), nhầm công thức sin (đường-mặt) với cos (hai mặt/hai đường), quên trị tuyệt đối khi tính góc, chia sai dấu -2 khi tìm tâm mặt cầu, hay quên bình phương R. Chỉ ra lỗi sai đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi tính đúng, hãy ra thêm 1 bài đổi số liệu để tôi tự luyện lại.
```
