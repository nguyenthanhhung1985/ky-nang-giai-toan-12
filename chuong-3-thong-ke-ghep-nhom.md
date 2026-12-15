# 📘 Chương III: Các số đặc trưng đo mức độ phân tán của mẫu số liệu ghép nhóm (Toán 12)

> **Cách tự ôn:** Chú ý phân biệt **tần số từng nhóm** với **tần số tích lũy**, và nhớ đúng ký hiệu khi bấm máy tính cầm tay. Tự nháp trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Khoảng biến thiên & Khoảng tứ phân vị (Bài 9)

### 1. Quy trình & Công thức chuẩn (Toán 12 – Kết nối tri thức)
Cho mẫu số liệu ghép nhóm gồm các nhóm $[a_1; a_2),\; [a_2; a_3),\; \dots,\; [a_k; a_{k+1})$ với tần số lần lượt là $m_1, m_2, \dots, m_k$ và cỡ mẫu $n = m_1 + m_2 + \dots + m_k$:

- **Khoảng biến thiên ($R$):** Nếu nhóm đầu và nhóm cuối đều có dữ liệu ($m_1 > 0, m_k > 0$) thì:
  $$R = a_{k+1} - a_1$$
  *(Lưu ý: Nếu đầu bảng hoặc cuối bảng có nhóm tần số bằng $0$ thì phải bỏ nhóm đó đi trước khi lấy đầu mút).*

- **Khoảng tứ phân vị ($\Delta_Q = Q_3 - Q_1$):**
  1. **Tìm $Q_1$:** Tính $\frac{n}{4}$. Nhóm đầu tiên $[a_p; a_{p+1})$ có tần số tích lũy $\ge \dfrac{n}{4}$ là nhóm chứa $Q_1$:
     $$Q_1 = a_p + \dfrac{\frac{n}{4} - (m_1 + \dots + m_{p-1})}{m_p} \cdot (a_{p+1} - a_p)$$
  2. **Tìm $Q_3$:** Tính $\dfrac{3n}{4}$. Nhóm đầu tiên $[a_q; a_{q+1})$ có tần số tích lũy $\ge \dfrac{3n}{4}$ là nhóm chứa $Q_3$:
     $$Q_3 = a_q + \dfrac{\frac{3n}{4} - (m_1 + \dots + m_{q-1})}{m_q} \cdot (a_{q+1} - a_q)$$
  3. **Kết luận:** $\Delta_Q = Q_3 - Q_1$.

*Ý nghĩa cần nhớ:* Khoảng biến thiên $R$ và Khoảng tứ phân vị $\Delta_Q$ càng lớn thì mẫu số liệu càng phân tán; riêng **$\Delta_Q$ không bị ảnh hưởng bởi các giá trị bất thường** (ngoại lệ), còn $R$ thì có.

### 2. Ba "cái bẫy" hay mất điểm
1. **Lấy hiệu hai giá trị đại diện làm Khoảng biến thiên:** Lấy $x_k - x_1$ là **SAI** $\rightarrow$ Phải lấy **đầu mút phải nhóm cuối trừ đầu mút trái nhóm đầu** ($a_{k+1} - a_1$).
2. **Không loại nhóm tần số bằng $0$ ở hai đầu:** Đề cho nhóm đầu $[150; 155)$ có tần số $0$ nhưng học sinh vẫn lấy $a_1 = 150$ là sai.
3. **Nhầm tần số $m_p$ với tần số tích lũy ở mẫu số công thức $Q_1, Q_3$:** Mẫu số là **tần số riêng $m_p$** của nhóm chứa $Q_1$ (không phải tần số tích lũy), còn trên tử mới trừ đi tổng tần số tích lũy của các nhóm đứng trước nó.

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Bẫy nhóm rỗng):** Bảng sau thống kê chiều cao ($\text{cm}$) của học sinh lớp 12A:

| Chiều cao (cm) | $[150; 155)$ | $[155; 160)$ | $[160; 165)$ | $[165; 170)$ | $[170; 175)$ | $[175; 180)$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Số học sinh | $0$ | $4$ | $12$ | $14$ | $8$ | $2$ |

Tính khoảng biến thiên $R$ của mẫu số liệu ghép nhóm trên ($\text{cm}$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Nhóm $[150; 155)$ có tần số $0$ (không chứa dữ liệu) nên loại bỏ.
- Nhóm đầu tiên có dữ liệu là $[155; 160)$ (đầu mút trái $155$); nhóm cuối cùng có dữ liệu là $[175; 180)$ (đầu mút phải $180$).
- $R = 180 - 155 = 25$.
- **Đáp số:** `25` *(Bẫy: lấy $180 - 150 = 30$ hoặc lấy hiệu giá trị đại diện $177{,}5 - 157{,}5 = 20$ đều sai).*

</details>

**Bài 1.2:** Thống kê thời gian tự học mỗi ngày (phút) của $40$ học sinh cho bảng sau:

| Thời gian (phút) | $[20; 40)$ | $[40; 60)$ | $[60; 80)$ | $[80; 100)$ | $[100; 120)$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Số học sinh | $6$ | $10$ | $12$ | $8$ | $4$ |

Tính khoảng tứ phân vị $\Delta_Q$ của mẫu số liệu ghép nhóm trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Cỡ mẫu $n = 6 + 10 + 12 + 8 + 4 = 40$. Lập dãy tần số tích lũy: $6 \rightarrow 16 \rightarrow 28 \rightarrow 36 \rightarrow 40$.
- $\dfrac{n}{4} = 10 \Rightarrow$ Nhóm chứa $Q_1$ là $[40; 60)$:
  $$Q_1 = 40 + \dfrac{10 - 6}{10} \cdot (60 - 40) = 40 + 8 = 48$$
- $\frac{3n}{4} = 30 \Rightarrow$ Nhóm chứa $Q_3$ là $[80; 100)$:
  $$Q_3 = 80 + \frac{30 - 28}{8} \cdot (100 - 80) = 80 + 5 = 85$$
- Khoảng tứ phân vị: $\Delta_Q = Q_3 - Q_1 = 85 - 48 = 37$.
- **Đáp số:** `37`

</details>

---

## 🔹 Kỹ năng 02: Phương sai, Độ lệch chuẩn & So sánh độ ổn định (Bài 10)

### 1. Quy trình giải chuẩn 3 bước
- **Bước 1 (Tính giá trị đại diện từng nhóm):** Với nhóm $[a_i; a_{i+1})$ thì giá trị đại diện là $x_i = \dfrac{a_i + a_{i+1}}{2}$.
- **Bước 2 (Tính số trung bình $\bar{x}$):**
  $$\bar{x} = \dfrac{m_1x_1 + m_2x_2 + \dots + m_kx_k}{n}$$
- **Bước 3 (Tính Phương sai $s^2$ và Độ lệch chuẩn $s$):**
  $$s^2 = \dfrac{1}{n}\left[m_1(x_1 - \bar{x})^2 + \dots + m_k(x_k - \bar{x})^2\right] = \dfrac{m_1x_1^2 + \dots + m_kx_k^2}{n} - \bar{x}^2$$
  $$s = \sqrt{s^2}$$

*Ý nghĩa cần nhớ:* Để so sánh hai mẫu số liệu có số trung bình xấp xỉ nhau, mẫu nào có **phương sai $s^2$ (hoặc độ lệch chuẩn $s$) nhỏ hơn** thì mức độ phân tán nhỏ hơn $\Rightarrow$ **ổn định / đồng đều hơn**.

### 2. Ba "cái bẫy" hay mất điểm (Đặc biệt khi bấm máy tính Casio!)
1. **Đọc nhầm ký hiệu trên máy tính cầm tay (Casio 580VNX / 880BTG):** Trong bảng kết quả thống kê của máy tính có cả $\sigma_x$ (chia cho $n$) và $s_x$ (chia cho $n-1$). Theo sách **Toán 12 Kết nối tri thức**, công thức chia cho $n$ nên **BẮT BUỘC phải đọc $\sigma^2_x$ (phương sai) và $\sigma_x$ (độ lệch chuẩn)**! Nếu đọc nhầm sang $s_x$ là bị lệch đáp số ngay.
2. **Quên bật cột Tần số (`Frequency`) trên máy tính:** Nhập mỗi cột giá trị đại diện $x_i$ mà quên nhập cột $m_i$.
3. **Nhầm kết luận "lớn hơn thì tốt hơn":** Trong bài toán năng suất/thành tích thi đấu/kích thước sản phẩm, nhiều em thấy $s$ lớn lại tưởng tốt hơn $\rightarrow$ Sai! $s$ càng **nhỏ** thì chất lượng càng **đồng đều, ít rủi ro**.

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Chống bẫy đọc nhầm máy tính):** Thời gian hoàn thành một bài kiểm tra (phút) của $20$ học sinh được thống kê trong bảng sau:

| Thời gian (phút) | $[10; 14)$ | $[14; 18)$ | $[18; 22)$ | $[22; 26)$ |
| :--- | :---: | :---: | :---: | :---: |
| Số học sinh | $3$ | $7$ | $6$ | $4$ |

Tính độ lệch chuẩn $s$ của mẫu số liệu ghép nhóm trên (làm tròn kết quả đến hàng phần trăm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Giá trị đại diện các nhóm lần lượt là: $12;\; 16;\; 20;\; 24$. Cỡ mẫu $n = 20$.
- Số trung bình: $\bar{x} = \dfrac{3\cdot 12 + 7\cdot 16 + 6\cdot 20 + 4\cdot 24}{20} = \dfrac{364}{20} = 18{,}2$.
- Phương sai (chia cho $n = 20$):
  $$s^2 = \dfrac{3(12 - 18{,}2)^2 + 7(16 - 18{,}2)^2 + 6(20 - 18{,}2)^2 + 4(24 - 18{,}2)^2}{20} = \dfrac{303{,}2}{20} = 15{,}16$$
- Độ lệch chuẩn: $s = \sqrt{15{,}16} \approx 3{,}8935...$
- Làm tròn đến hàng phần trăm: **Đáp số:** `3,89` *(Cảnh báo: nếu bấm máy tính đọc nhầm sang $s_x$ chia cho $n-1=19$ sẽ ra sai thành `3,99`).*

</details>

**Bài 2.2 (So sánh độ ổn định):** Kết quả đo đường kính ($\text{mm}$) của $25$ chi tiết máy do Máy A sản xuất có số trung bình $\bar{x}_A = 20$ và phương sai $s_A^2 = 0{,}64$. Trên mẫu $25$ chi tiết máy của Máy B, kết quả đo như sau:

| Đường kính (mm) | $[18; 19)$ | $[19; 20)$ | $[20; 21)$ | $[21; 22)$ |
| :--- | :---: | :---: | :---: | :---: |
| Số chi tiết | $3$ | $9$ | $10$ | $3$ |

Tính độ lệch chuẩn $s_B$ của mẫu số liệu Máy B (làm tròn kết quả đến hàng phần trăm) và cho biết máy nào sản xuất đồng đều hơn?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Giá trị đại diện của Máy B là: $18{,}5;\; 19{,}5;\; 20{,}5;\; 21{,}5$ với $n = 25$.
- $\bar{x}_B = \dfrac{3\cdot 18{,}5 + 9\cdot 19{,}5 + 10\cdot 20{,}5 + 3\cdot 21{,}5}{25} = \dfrac{500{,}5}{25} = 20{,}02$.
- Phương sai: $s_B^2 = \dfrac{3\cdot 18{,}5^2 + 9\cdot 19{,}5^2 + 10\cdot 20{,}5^2 + 3\cdot 21{,}5^2}{25} - 20{,}02^2 = 401{,}53 - 400{,}8004 = 0{,}7296$.
- Độ lệch chuẩn: $s_B = \sqrt{0{,}7296} \approx 0{,}854... \approx 0{,}85$.
- So sánh: Vì $s_A = \sqrt{0{,}64} = 0{,}80 < s_B \approx 0{,}85$ nên **Máy A sản xuất đồng đều hơn**.
- **Đáp số ($s_B$):** `0,85`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho cả Chương III (Copy dán vào ChatGPT / Gemini)
Nếu bị kẹt khi làm bài tập thống kê ghép nhóm, bấm **Copy** khung dưới đây dán vào AI kèm bảng số liệu và bước tính của em:

```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Chương III (Mẫu số liệu ghép nhóm - sách Kết nối tri thức).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi bảng số liệu và bài làm nháp, TUYỆT ĐỐI KHÔNG tính hộ ra đáp số ngay.
2. Kiểm tra giúp tôi: tôi có quên loại nhóm tần số 0 khi tính R không, có nhầm tần số riêng với tần số tích lũy trong công thức Q1/Q3 không, và nhớ nhắc tôi công thức phương sai phải chia cho n (tương ứng ký hiệu sigma trên máy tính Casio, không phải n-1). Chỉ ra lỗi sai đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi tính đúng, hãy ra thêm 1 bảng số liệu mới để tôi tự luyện lại.
```
