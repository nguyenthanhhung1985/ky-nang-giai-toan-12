# 📘 Chương I: Ứng dụng đạo hàm để khảo sát và vẽ đồ thị hàm số (Toán 12)

> **Cách tự ôn:** Đọc quy trình & bẫy sai $\rightarrow$ Tự giải ra giấy nháp $\rightarrow$ Mới bấm mở **Gợi ý / Đáp số** để tự kiểm tra.

---

## 🔹 Kỹ năng 01: Tính đơn điệu & Cực trị (Né bẫy thường gặp)

### 1. Quy trình giải chuẩn 3 bước
- **Bước 1 (Điều kiện xác định):** Tìm tập xác định $D$ (mẫu số $\ne 0$, trong căn $\ge 0$, trong logarit $> 0$).
- **Bước 2 (Đạo hàm & Điểm tới hạn):** Tính $y'$, giải $y' = 0$ và tìm các điểm làm $y'$ không xác định thuộc $D$.
- **Bước 3 (Bảng biến thiên & Kết luận):** Kẻ 2 sọc `||` tại điểm gián đoạn và kết luận **từng khoảng rời nhau**.

*Ví dụ nhanh:* Với $y = \dfrac{x^2 + 3}{x + 1}$ có $D = \mathbb{R}\setminus\{-1\}$, $y' = \dfrac{x^2 + 2x - 3}{(x+1)^2} = 0 \Leftrightarrow x = -3$ hoặc $x = 1$. Hàm số nghịch biến trên từng khoảng $(-3; -1)$ và $(-1; 1)$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Gộp khoảng qua điểm gián đoạn:** Kết luận $(-3; 1)$ hoặc $(-3; -1) \cup (-1; 1)$ là **SAI** $\rightarrow$ Phải tách bằng chữ **"và"**.
2. **Quên điều kiện điểm gián đoạn ngoài khoảng $K$:** Với $y = \dfrac{ax+b}{cx+d}$ đơn điệu trên $K$, ngoài $ad - bc > 0$ (hoặc $< 0$), phải có $-\dfrac{d}{c} \notin K$.
3. **Nhầm cực trị hàm số với đồ thị:** Cực trị *hàm số* là $x_0$; cực trị *đồ thị* là điểm $M(x_0; y_0)$.

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1:** Có bao nhiêu giá trị nguyên của tham số $m$ để hàm số $y = \dfrac{mx + 9}{x + m}$ nghịch biến trên khoảng $(-1; +\infty)$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Kiểm tra 2 điều kiện đồng thời: $m^2 - 9 < 0 \Leftrightarrow -3 < m < 3$ và điểm gián đoạn $x = -m \notin (-1; +\infty) \Leftrightarrow -m \le -1 \Leftrightarrow m \ge 1$.
- Giao lại được $1 \le m < 3 \Rightarrow m \in \{1; 2\}$.
- **Đáp số:** `2` *(Bẫy: quên $-m \le -1$ sẽ đếm nhầm ra `5`).*

</details>

**Bài 1.2:** Cho hàm số $y = x^3 - 3x^2 + 2$. Tính khoảng cách giữa hai điểm cực trị của đồ thị hàm số đó (làm tròn đến hàng phần mười).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- $y' = 3x^2 - 6x = 0 \Leftrightarrow x = 0$ hoặc $x = 2$. Hai điểm cực trị là $A(0; 2)$ và $B(2; -2)$.
- $AB = \sqrt{(2-0)^2 + (-2-2)^2} = \sqrt{20} \approx 4{,}472...$
- **Đáp số:** `4,5`

</details>

---

## 🔹 Kỹ năng 02: Giá trị lớn nhất – Nhỏ nhất & Đường tiệm cận

### 1. Quy trình giải chuẩn
- **Tìm GTLN – GTNN trên $[a; b]$:** Giải $y' = 0$ (chỉ lấy nghiệm thuộc $(a; b)$) $\rightarrow$ tính $f(a), f(b)$ và $f(x_i)$ $\rightarrow$ chọn số lớn nhất / nhỏ nhất.
- **Tìm 3 đường tiệm cận:**
  + **Tiệm cận ngang:** Tính $\lim_{x \to +\infty} f(x)$ và $\lim_{x \to -\infty} f(x)$.
  + **Tiệm cận đứng:** Nghiệm mẫu số $x_0$ khiến giới hạn phải hoặc trái tiến ra $\pm\infty$.
  + **Tiệm cận xiên:** $y = ax + b$ ($a \ne 0$) thỏa $\lim_{x \to \pm\infty}[f(x) - (ax+b)] = 0$.

*Ví dụ nhanh:* Trên $[1; 4]$, hàm $y = x + \dfrac{4}{x}$ có $y' = 1 - \dfrac{4}{x^2} = 0 \Leftrightarrow x = 2 \in [1; 4]$. Có $y(1)=5, y(2)=4, y(4)=5 \Rightarrow \max = 5, \min = 4$. TCĐ: $x = 0$; TCX: $y = x$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Nghiệm mẫu trùng nghiệm tử:** Nếu thay $x_0$ vào tử cũng bằng $0$ và rút gọn hết làm giới hạn hữu hạn thì $x = x_0$ **không** phải TCĐ.
2. **Dấu căn thức khi $x \to -\infty$:** Đưa $x^2$ ra ngoài căn nhớ $\sqrt{x^2} = |x| = -x$ khi $x \to -\infty$.
3. **Bẫy chiều biến thiên khi tìm $m$:** Tìm được $m$ từ $\max/\min$ trên $[u; v]$ phải thử lại xem có khớp dấu $y'$ đang giả sử không.

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1:** Tìm tổng số đường tiệm cận đứng và tiệm cận ngang của đồ thị hàm số $y = \dfrac{\sqrt{x^2 + 3} - 2}{x - 1}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Tại $x = 1$: $\lim_{x \to 1} \dfrac{\sqrt{x^2+3}-2}{x-1} = \lim_{x \to 1} \dfrac{x+1}{\sqrt{x^2+3}+2} = \dfrac{1}{2}$ (hữu hạn $\Rightarrow$ 0 TCĐ).
- Khi $x \to +\infty$: $\lim y = 1$ (TCN $y = 1$). Khi $x \to -\infty$: $\lim y = -1$ (TCN $y = -1$).
- **Đáp số:** `2`

</details>

**Bài 2.2:** Tìm giá trị của tham số thực $m$ để hàm số $y = \dfrac{x + m}{x + 1}$ có giá trị lớn nhất trên đoạn $[1; 2]$ bằng $4$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- $y' = \dfrac{1 - m}{(x+1)^2}$.
- Nếu $m < 1$: $\max_{[1;2]} y = y(2) = \frac{2+m}{3} = 4 \Leftrightarrow m = 10$ (**Loại** vì không thỏa $m < 1$).
- Nếu $m > 1$: $\max_{[1;2]} y = y(1) = \dfrac{1+m}{2} = 4 \Leftrightarrow m = 7$ (**Nhận**).
- **Đáp số:** `7`

</details>

---

## 🔹 Kỹ năng 03: Bài toán Tối ưu hóa gắn thực tiễn

### 1. Quy trình giải chuẩn 4 bước
- **Bước 1:** Đặt ẩn $x$ và tìm chặt chẽ miền điều kiện $(a; b)$ hoặc $[a; b]$.
- **Bước 2:** Lập hàm mục tiêu $y = f(x)$ theo đúng 1 biến $x$.
- **Bước 3:** Giải $f'(x) = 0$, lập bảng biến thiên trên miền đã đặt để tìm cực trị.
- **Bước 4:** Đọc lại đề xem hỏi **$x_0$** hay **$f(x_0)$**, kiểm tra **đơn vị** và **cách làm tròn**.

### 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm đại lượng hỏi:** Đề hỏi giá bán $x$ nhưng lại điền lợi nhuận $f(x)$ (hoặc ngược lại).
2. **Quên nhân 2 phần cắt góc:** Tấm bìa cạnh $12$ cắt 4 góc cạnh $x$ thì cạnh còn lại là $12 - 2x > 0 \Rightarrow 0 < x < 6$.
3. **Lệch đơn vị:** Cho nghìn đồng nhưng hỏi triệu đồng; cho $\text{cm}$ nhưng hỏi lít.

### 3. Bài tập tự luyện (Kỹ năng 03)
**Bài 3.1:** Từ tấm tôn hình vuông cạnh $12\text{ dm}$, cắt bỏ ở bốn góc bốn hình vuông bằng nhau cạnh $x\text{ (dm)}$ rồi gập thành hộp không nắp. Tìm $x$ để thể tích hộp lớn nhất.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 3.1</summary>

- $V(x) = x(12 - 2x)^2 = 4x(6-x)^2$ với $x \in (0; 6)$.
- $V'(x) = 4(6-x)(6 - 3x) = 0 \Leftrightarrow x = 2 \in (0; 6)$.
- **Đáp số:** `2`

</details>

**Bài 3.2:** Một doanh nghiệp bán sản phẩm giá $100$ nghìn đồng/sp thì bán được $200$ sp/tuần. Cứ giảm giá $5$ nghìn đồng/sp thì bán thêm được $20$ sp/tuần. Chi phí sản xuất là $40$ nghìn đồng/sp. Cần bán giá bao nhiêu nghìn đồng/sp để lợi nhuận tuần lớn nhất?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 3.2</summary>

- Gọi $k$ là số lần giảm giá $5$ nghìn đồng. Lợi nhuận $L(k) = (60 - 5k)(200 + 20k) = -100k^2 + 200k + 12000$.
- $L'(k) = -200k + 200 = 0 \Leftrightarrow k = 1$. Giá bán tối ưu là $100 - 5 \cdot 1 = 95$.
- **Đáp số:** `95`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho cả Chương I (Copy dán vào ChatGPT / Gemini)
Nếu bị kẹt ở bất kỳ bài nào thuộc Chương I, bấm **Copy** khung dưới đây dán vào AI kèm phần bài em đang nháp dở:

```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Chương I (Đơn điệu, Cực trị, GTLN-GTNN, Tiệm cận, Tối ưu thực tế).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi đề và bài nháp, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Chỉ đọc xem tôi làm đúng tới dòng nào, kiểm tra các lỗi hay sai (tập xác định, gộp khoảng gián đoạn, nghiệm tử trùng nghiệm mẫu ở TCĐ, dấu căn khi x -> -vô cực, điều kiện biên thực tế) và gợi ý ngắn 1 bước để tôi tự làm tiếp.
3. Khi tôi ra đáp số đúng, hãy tạo thêm 1 bài đổi số để tôi tự luyện lại.
```
