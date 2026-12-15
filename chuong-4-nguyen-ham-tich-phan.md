# 📘 Chương IV: Nguyên hàm và Tích phân (Toán 12)

> **Cách tự ôn:** Cẩn thận hệ số $\dfrac{1}{a}$, dấu trị tuyệt đối trong $\ln|...|$ và phân biệt rõ khi nào **có $\pi$** hay **không có $\pi$** ở bài thể tích. Tự nháp trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Nguyên hàm & Bẫy tìm hằng số $C$ (Bài 11)

### 1. Quy trình giải chuẩn 3 bước
- **Bước 1 (Biến đổi về tổng/hiệu cơ bản):** Không có công thức nguyên hàm cho tích hay thương tổng quát $\rightarrow$ phải **khai triển tích**, **tách phân thức** hoặc **hạ bậc lượng giác** trước.
- **Bước 2 (Áp dụng bảng nguyên hàm & hệ số mở rộng):**
  + $\int \dfrac{1}{x}\,dx = \ln|x| + C$, $\quad\int a^x\,dx = \dfrac{a^x}{\ln a} + C$ ($0 < a \ne 1$).
  + Công thức mở rộng bậc nhất: Nếu $\int f(x)\,dx = F(x) + C$ thì $\int f(ax+b)\,dx = \dfrac{1}{a}F(ax+b) + C$ ($a \ne 0$).
- **Bước 3 (Tìm $C$ theo giả thiết $F(x_0) = y_0$):** Khi phá dấu trị tuyệt đối $|u(x)|$ trên một khoảng cho trước, xét kỹ dấu của $u(x)$ trên khoảng đó (nếu $u(x) < 0$ thì $|u(x)| = -u(x)$).

*Ví dụ thực tế (Vận tốc – Quãng đường):* Quãng đường đi được từ thời điểm $t_1$ đến $t_2$ là $s = \int_{t_1}^{t_2} v(t)\,dt = F(t_2) - F(t_1)$ (chỉ tính trên khoảng thời gian xe còn chuyển động $v(t) \ge 0$).

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên chia hệ số $a$ trong $\int f(ax+b)\,dx$:** Ví dụ $\int \dfrac{1}{2x+3}\,dx$ lại viết thành $\ln|2x+3|$ (thiếu $\dfrac{1}{2}$), hoặc $\int \cos 2x\,dx$ viết thành $\sin 2x$.
2. **Quên dấu trị tuyệt đối khi đề cho $x_0$ ở miền âm:** Cho $f(x) = \dfrac{1}{x}$ trên $(-\infty; 0)$ và $F(-1) = 2$, phải viết $F(x) = \ln(-x) + C$ (nhiều em quên trị tuyệt đối nên thay $x = -1$ vào $\ln x$ thấy vô nghiệm rồi bó tay!).
3. **Bẫy "xe đã dừng hẳn trước mốc thời gian đề hỏi":** Đề hỏi quãng đường đi trong $5$ giây kể từ lúc hãm phanh, nhưng thực tế đến giây thứ $3$ vận tốc đã về $0$ $\rightarrow$ chỉ được tính tích phân từ $0$ đến $3$, **không** tính từ $0$ đến $5$!

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Bẫy hệ số $\dfrac{1}{a}$ & miền âm):** Cho $F(x)$ là một nguyên hàm của hàm số $f(x) = \dfrac{4}{2x + 3} + 3x^2$ trên khoảng $\left(-\infty; -\dfrac{3}{2}\right)$ thỏa mãn $F(-2) = 1$. Tính giá trị của $F(-3)$ (làm tròn kết quả đến hàng phần mười).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- $\int \left(\dfrac{4}{2x+3} + 3x^2\right)dx = 4 \cdot \dfrac{1}{2}\ln|2x+3| + x^3 + C = 2\ln|2x+3| + x^3 + C$.
- Vì $x < -\dfrac{3}{2} \Rightarrow 2x + 3 < 0$, nên $F(x) = 2\ln(-2x - 3) + x^3 + C$.
- Từ $F(-2) = 1$: $2\ln(1) + (-2)^3 + C = 1 \Leftrightarrow 0 - 8 + C = 1 \Leftrightarrow C = 9$.
- Vậy $F(-3) = 2\ln(3) + (-3)^3 + 9 = 2\ln 3 - 18 \approx -15{,}8027...$
- Làm tròn đến hàng phần mười: **Đáp số:** `-15,8`

</details>

**Bài 1.2 (Bẫy xe dừng hẳn):** Một ô tô đang chạy với vận tốc $18\text{ m/s}$ thì người lái đạp phanh; từ thời điểm đó, ô tô chuyển động chậm dần đều với vận tốc $v(t) = -6t + 18\text{ (m/s)}$, trong đó $t$ là khoảng thời gian tính bằng giây kể từ lúc bắt đầu đạp phanh. Hỏi trong khoảng thời gian $5$ giây kể từ lúc đạp phanh, ô tô đi được quãng đường bao nhiêu mét?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Tìm thời điểm xe dừng hẳn: $v(t) = 0 \Leftrightarrow -6t + 18 = 0 \Leftrightarrow t = 3\text{ (giây)}$.
- Từ giây thứ $3$ đến giây thứ $5$, xe đứng yên ($v = 0$) nên chỉ tính quãng đường trong $3$ giây đầu:
  $$s = \int_0^3 (-6t + 18)\,dt = \left.(-3t^2 + 18t)\right|_0^3 = -27 + 54 = 27\text{ (m)}$$
- **Đáp số:** `27` *(Bẫy: bấm thẳng $\int_0^5 (-6t+18)\,dt$ sẽ ra sai thành `15`).*

</details>

---

## 🔹 Kỹ năng 02: Tích phân trị tuyệt đối & Đổi biến giữ cận (Bài 12)

### 1. Quy trình giải chuẩn 3 bước
- **Bước 1 (Xử lý biểu thức dưới dấu tích phân):** Nếu có giá trị tuyệt đối $|g(x)|$ hoặc hàm cho bởi 2 công thức, giải $g(x) = 0$ (hoặc tìm điểm chia nhánh) nằm trong $(a; b)$ để **tách tích phân** thành tổng các đoạn con.
- **Bước 2 (Nếu gặp dạng $\int_a^b f(mx + n)\,dx$):** Đặt $t = mx + n \Rightarrow dt = m\,dx \Rightarrow dx = \dfrac{dt}{m}$, đồng thời **đổi cả hai cận** $x=a \to t_1$ và $x=b \to t_2$.
- **Bước 3 (Cộng trừ tích phân):** Áp dụng $\int_a^b = \int_a^c + \int_c^b$ và $\int_a^b = -\int_b^a$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Bỏ quên dấu trị tuyệt đối:** Viết $\int_{-1}^2 |x^2 - 1|\,dx = \left|\int_{-1}^2 (x^2 - 1)\,dx\right|$ là **SAI NGHIÊM TRỌNG** vì phần âm và phần dương bên trong dấu tích phân tự triệt tiêu nhau!
2. **Quên nhân/chia hệ số $m$ khi đổi biến $t = mx + n$:** Viết $\int_0^1 f(3x+1)\,dx = \int_1^4 f(t)\,dt$ (quên $\frac{1}{3}$ ở phía trước).
3. **Đảo cận nhưng quên đổi dấu trừ:** Ví dụ khi đổi biến ra cận trên nhỏ hơn cận dưới, nếu đổi lại thứ tự cận phải đặt dấu `−` ra trước.

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Tích phân trị tuyệt đối):** Tính tích phân $I = \int_{-1}^2 |x^2 - 1|\,dx$ (làm tròn kết quả đến hàng phần trăm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Trên $[-1; 1]$ có $x^2 - 1 \le 0 \Rightarrow |x^2 - 1| = 1 - x^2$.
- Trên $[1; 2]$ có $x^2 - 1 \ge 0 \Rightarrow |x^2 - 1| = x^2 - 1$.
- Tách tích phân:
  $$I = \int_{-1}^1 (1 - x^2)\,dx + \int_1^2 (x^2 - 1)\,dx = \left.\left(x - \dfrac{x^3}{3}\right)\right|_{-1}^1 + \left.\left(\dfrac{x^3}{3} - x\right)\right|_1^2 = \dfrac{4}{3} + \dfrac{4}{3} = \dfrac{8}{3} \approx 2{,}666...$$
- Làm tròn đến hàng phần trăm: **Đáp số:** `2,67` *(Bẫy: đưa trị tuyệt đối ra ngoài sẽ ra sai thành `0`).*

</details>

**Bài 2.2 (Đổi biến ghép cận):** Cho hàm số $f(x)$ liên tục trên $\mathbb{R}$ thỏa mãn $\int_1^5 f(x)\,dx = 12$ và $\int_0^1 f(3x + 1)\,dx = 2$. Tính $I = \int_4^5 f(x)\,dx$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Đặt $t = 3x + 1 \Rightarrow dt = 3\,dx \Rightarrow dx = \dfrac{dt}{3}$. Đổi cận: $x = 0 \Rightarrow t = 1$; $x = 1 \Rightarrow t = 4$.
- Suy ra $\int_0^1 f(3x+1)\,dx = \dfrac{1}{3}\int_1^4 f(t)\,dt = 2 \Rightarrow \int_1^4 f(x)\,dx = 6$.
- Tách cận: $\int_1^5 f(x)\,dx = \int_1^4 f(x)\,dx + \int_4^5 f(x)\,dx \Rightarrow 12 = 6 + I \Rightarrow I = 6$.
- **Đáp số:** `6`

</details>

---

## 🔹 Kỹ năng 03: Ứng dụng Tích phân tính Diện tích & Thể tích (Bài 13)

### 1. Bảng phân biệt công thức (Không được nhầm!)
- **Diện tích hình phẳng** giới hạn bởi $y = f(x)$, $y = g(x)$ và $x = a$, $x = b$:
  $$S = \int_a^b |f(x) - g(x)|\,dx$$
  *(Nếu đề **chưa cho sẵn $a, b$**, giải phương trình $f(x) = g(x)$ lấy nghiệm nhỏ nhất làm $a$, nghiệm lớn nhất làm $b$).*
- **Thể tích vật thể có thiết diện $S(x)$** vuông góc với $Ox$ (với $a \le x \le b$):
  $$V = \int_a^b S(x)\,dx \quad \text{(KHÔNG có } \pi\text{)}$$
- **Thể tích khối tròn xoay** khi quay hình phẳng giới hạn bởi $y = f(x)$, trục $Ox$, $x = a$, $x = b$ quanh trục $Ox$:
  $$V = \pi \int_a^b [f(x)]^2\,dx \quad \text{(CÓ } \pi \text{ và bình phương)}$$

### 2. Ba "cái bẫy" hay mất điểm
1. **Gắn nhầm $\pi$ vào bài toán thiết diện $S(x)$:** Đề cho thiết diện là *hình vuông* hoặc *tam giác đều* thì $V = \int_a^b S(x)\,dx$ (**không** có $\pi$); chỉ khi **quay quanh trục $Ox$** tạo khối tròn xoay mới có $\pi$!
2. **Sai công thức tròn xoay giữa 2 đồ thị:** Nếu quay miền phẳng giới hạn bởi $y = f(x)$ và $y = g(x)$ (nằm cùng phía so với $Ox$) quanh $Ox$, công thức đúng là $\pi \int_a^b \left|[f(x)]^2 - [g(x)]^2\right|dx$ — tuyệt đối **không** viết thành $\pi \int_a^b [f(x) - g(x)]^2\,dx$.
3. **Quên giải phương trình hoành độ giao điểm:** Đề không cho $x = a, x = b$ nhưng học sinh tự đoán cận bằng mắt hoặc lấy đại $0$ đến $1$.

### 3. Bài tập tự luyện (Kỹ năng 03)
**Bài 3.1 (Diện tích chưa cho cận):** Tính diện tích $S$ của hình phẳng giới hạn bởi hai đồ thị hàm số $y = x^2 - 2x$ và $y = x$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 3.1</summary>

- Giải phương trình hoành độ giao điểm: $x^2 - 2x = x \Leftrightarrow x^2 - 3x = 0 \Leftrightarrow x = 0$ hoặc $x = 3$.
- Diện tích hình phẳng: $S = \int_0^3 |x^2 - 3x|\,dx = \int_0^3 (3x - x^2)\,dx = \left.\left(\dfrac{3x^2}{2} - \dfrac{x^3}{3}\right)\right|_0^3 = \dfrac{27}{2} - 9 = 4{,}5$.
- **Đáp số:** `4,5`

</details>

**Bài 3.2 (Bẫy thiết diện không có $\pi$):** Cắt một vật thể bởi hai mặt phẳng vuông góc với trục $Ox$ tại $x = 0$ và $x = 2$. Một mặt phẳng tùy ý vuông góc với trục $Ox$ tại điểm có hoành độ $x$ ($0 \le x \le 2$) cắt vật thể theo thiết diện là một **hình vuông** có cạnh bằng $\sqrt{x^3 + 1}$. Tính thể tích của vật thể đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 3.2</summary>

- Diện tích thiết diện hình vuông: $S(x) = (\text{cạnh})^2 = \left(\sqrt{x^3 + 1}\right)^2 = x^3 + 1$.
- Thể tích vật thể (**không** nhân $\pi$):
  $$V = \int_0^2 (x^3 + 1)\,dx = \left.\left(\frac{x^4}{4} + x\right)\right|_0^2 = (4 + 2) - 0 = 6$$
- **Đáp số:** `6` *(Bẫy: rất nhiều bạn nhầm sang khối tròn xoay nên nhân thêm $\pi$ thành $6\pi$, hoặc quên bình phương cạnh).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho cả Chương IV (Copy dán vào ChatGPT / Gemini)
Nếu bị kẹt ở bất kỳ bài nào thuộc Chương IV, bấm **Copy** khung dưới đây dán vào AI kèm đề bài và bước nháp của em:

```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Chương IV (Nguyên hàm, Tích phân và Ứng dụng diện tích - thể tích).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi đề và bài làm nháp, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi các lỗi hay sai: quên hệ số 1/a trong f(ax+b), quên trị tuyệt đối trong ln|x| ở miền âm, xe dừng hẳn trước mốc t, đưa trị tuyệt đối ra ngoài tích phân, hay nhầm chữ Pi giữa bài thiết diện S(x) với khối tròn xoay. Chỉ ra lỗi sai đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi tính đúng, hãy ra thêm 1 bài đổi số liệu để tôi tự luyện lại.
```
