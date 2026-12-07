---
layout: default
title: KPSWAP - Người bên cạnh
prob_id: KPSWAP
prob_name: Người bên cạnh
time: 1.0s
memory: 256MB
difficulty: Khá
tags: [Số học, Mô phỏng]
---

<style>
  /* Khung nhận xét & lưu ý */
  .note-box {
    background-color: #161b22;
    border-left: 4px solid #58a6ff;
    border-radius: 6px;
    padding: 14px 18px;
    margin: 16px 0;
  }
  .note-title {
    color: #58a6ff;
    font-weight: bold;
    margin-bottom: 6px;
    display: block;
  }

  /* Khung chứa hình vẽ minh họa (tự động cuộn ngang nếu xem trên điện thoại) */
  .diagram-box {
    background-color: #161b22;
    border: 1px solid #30363d;
    border-radius: 8px;
    padding: 16px;
    margin: 14px 0;
    text-align: center;
    overflow-x: auto;
  }
  .diagram-caption {
    font-size: 0.9rem;
    color: #8b949e;
    margin-top: 8px;
  }
</style>

<a href="../GiaiBai.html" class="back-btn">← Quay lại </a>

{% include prob-header.html %}

Có $n$ người (đánh số $1, 2, \dots, n$) đứng thành vòng tròn theo chiều ngược chiều kim đồng hồ, hướng vào tâm vòng tròn. Vị trí ban đầu của người số $1$ gọi là **vị trí xuất phát**.

Họ thực hiện $k$ lượt di chuyển: ở lượt $i$, người đang đứng tại vị trí xuất phát sẽ đổi chỗ với người đứng ngay bên phải mình liên tiếp $p_i$ lần (với $p_i$ là số nguyên tố thứ $i$).

**Yêu cầu:** Xác định số hiệu của người đứng bên phải và người đứng bên trái người $t$ sau khi kết thúc $k$ lượt di chuyển.

#### Input
* **Dòng 1:** Ba số nguyên $n, k, t$ ($3 \le n \le 5 \times 10^6$, $1 \le k \le 5 \times 10^5$, $1 \le t \le n$).

#### Ouput
* **Dòng 1:** Hai số nguyên lần lượt là người bên phải và người bên trái của người $t$.

#### Ví dụ

<div class="test-grid">
  <div class="test-box">
    <div class="test-header">
      <span>INPUT</span>
      <button class="copy-btn" onclick="copyTest(this)">Copy</button>
    </div>
    <pre class="test-data">5 3 1</pre>
  </div>

  <div class="test-box">
    <div class="test-header">
      <span>OUTPUT</span>
      <button class="copy-btn" onclick="copyTest(this)">Copy</button>
    </div>
    <pre class="test-data">3 5</pre>
  </div>
</div>

## Minh họa

* **Lượt 1:** Người $1$ đổi chỗ $p_1 = 2$ lần

<div class="diagram-box">
  <svg width="470" height="130" viewBox="0 0 470 130" style="max-width: none;" xmlns="http://www.w3.org/2000/svg" font-family="Consolas, monospace" font-size="14" font-weight="bold">
    <!-- Trạng thái 1: [1], 2, 3, 4, 5 -->
    <rect x="62" y="13" width="26" height="26" rx="4" fill="#1f2937" stroke="#3fb950" stroke-width="2"/>
    <text x="75" y="26" fill="#3fb950" text-anchor="middle" dominant-baseline="central">1</text>
    <circle cx="33" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="33" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">2</text>
    <circle cx="49" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="49" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">3</text>
    <circle cx="101" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="101" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">4</text>
    <circle cx="117" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="117" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">5</text>

    <line x1="142" y1="68" x2="170" y2="68" stroke="#58a6ff" stroke-width="2"/>
    <polygon points="170,63 178,68 170,73" fill="#58a6ff"/>

    <!-- Trạng thái 2: [2], 1, 3, 4, 5 -->
    <rect x="222" y="13" width="26" height="26" rx="4" fill="#1f2937" stroke="#58a6ff" stroke-width="2"/>
    <text x="235" y="26" fill="#58a6ff" text-anchor="middle" dominant-baseline="central">2</text>
    <circle cx="193" cy="56" r="13" fill="#0d1117" stroke="#3fb950" stroke-width="2"/>
    <text x="193" y="56" fill="#3fb950" text-anchor="middle" dominant-baseline="central">1</text>
    <circle cx="209" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="209" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">3</text>
    <circle cx="261" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="261" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">4</text>
    <circle cx="277" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="277" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">5</text>

    <line x1="302" y1="68" x2="330" y2="68" stroke="#58a6ff" stroke-width="2"/>
    <polygon points="330,63 338,68 330,73" fill="#58a6ff"/>

    <!-- Trạng thái 3: [2], 3, 1, 4, 5 -->
    <rect x="382" y="13" width="26" height="26" rx="4" fill="#1f2937" stroke="#58a6ff" stroke-width="2"/>
    <text x="395" y="26" fill="#58a6ff" text-anchor="middle" dominant-baseline="central">2</text>
    <circle cx="353" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="353" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">3</text>
    <circle cx="369" cy="105" r="13" fill="#0d1117" stroke="#3fb950" stroke-width="2"/>
    <text x="369" y="105" fill="#3fb950" text-anchor="middle" dominant-baseline="central">1</text>
    <circle cx="421" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="421" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">4</text>
    <circle cx="437" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="437" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">5</text>
  </svg>
</div>

* **Lượt 2:** Người $2$ đổi chỗ $p_2 = 3$ lần

<div class="diagram-box">
  <svg width="630" height="130" viewBox="0 0 630 130" style="max-width: none;" xmlns="http://www.w3.org/2000/svg" font-family="Consolas, monospace" font-size="14" font-weight="bold">
    <!-- Trạng thái 1: [2], 3, 1, 4, 5 -->
    <rect x="62" y="13" width="26" height="26" rx="4" fill="#1f2937" stroke="#3fb950" stroke-width="2"/>
    <text x="75" y="26" fill="#3fb950" text-anchor="middle" dominant-baseline="central">2</text>
    <circle cx="33" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="33" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">3</text>
    <circle cx="49" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="49" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">1</text>
    <circle cx="101" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="101" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">4</text>
    <circle cx="117" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="117" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">5</text>

    <line x1="142" y1="68" x2="170" y2="68" stroke="#58a6ff" stroke-width="2"/>
    <polygon points="170,63 178,68 170,73" fill="#58a6ff"/>

    <!-- Trạng thái 2: [3], 2, 1, 4, 5 -->
    <rect x="222" y="13" width="26" height="26" rx="4" fill="#1f2937" stroke="#58a6ff" stroke-width="2"/>
    <text x="235" y="26" fill="#58a6ff" text-anchor="middle" dominant-baseline="central">3</text>
    <circle cx="193" cy="56" r="13" fill="#0d1117" stroke="#3fb950" stroke-width="2"/>
    <text x="193" y="56" fill="#3fb950" text-anchor="middle" dominant-baseline="central">2</text>
    <circle cx="209" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="209" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">1</text>
    <circle cx="261" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="261" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">4</text>
    <circle cx="277" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="277" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">5</text>

    <line x1="302" y1="68" x2="330" y2="68" stroke="#58a6ff" stroke-width="2"/>
    <polygon points="330,63 338,68 330,73" fill="#58a6ff"/>

    <!-- Trạng thái 3: [3], 1, 2, 4, 5 -->
    <rect x="382" y="13" width="26" height="26" rx="4" fill="#1f2937" stroke="#58a6ff" stroke-width="2"/>
    <text x="395" y="26" fill="#58a6ff" text-anchor="middle" dominant-baseline="central">3</text>
    <circle cx="353" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="353" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">1</text>
    <circle cx="369" cy="105" r="13" fill="#0d1117" stroke="#3fb950" stroke-width="2"/>
    <text x="369" y="105" fill="#3fb950" text-anchor="middle" dominant-baseline="central">2</text>
    <circle cx="421" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="421" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">4</text>
    <circle cx="437" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="437" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">5</text>

    <line x1="462" y1="68" x2="490" y2="68" stroke="#58a6ff" stroke-width="2"/>
    <polygon points="490,63 498,68 490,73" fill="#58a6ff"/>

    <!-- Trạng thái 4: [3], 1, 4, 2, 5 -->
    <rect x="542" y="13" width="26" height="26" rx="4" fill="#1f2937" stroke="#58a6ff" stroke-width="2"/>
    <text x="555" y="26" fill="#58a6ff" text-anchor="middle" dominant-baseline="central">3</text>
    <circle cx="513" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="513" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">1</text>
    <circle cx="529" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="529" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">4</text>
    <circle cx="581" cy="105" r="13" fill="#0d1117" stroke="#3fb950" stroke-width="2"/>
    <text x="581" y="105" fill="#3fb950" text-anchor="middle" dominant-baseline="central">2</text>
    <circle cx="597" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="597" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">5</text>
  </svg>
</div>

* **Lượt 3:** Người $3$ đổi chỗ $p_3 = 5$ lần

<div class="diagram-box">
  <svg width="950" height="130" viewBox="0 0 950 130" style="max-width: none;" xmlns="http://www.w3.org/2000/svg" font-family="Consolas, monospace" font-size="14" font-weight="bold">
    <!-- Trạng thái 1: [3], 1, 4, 2, 5 -->
    <rect x="62" y="13" width="26" height="26" rx="4" fill="#1f2937" stroke="#3fb950" stroke-width="2"/>
    <text x="75" y="26" fill="#3fb950" text-anchor="middle" dominant-baseline="central">3</text>
    <circle cx="33" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="33" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">1</text>
    <circle cx="49" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="49" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">4</text>
    <circle cx="101" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="101" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">2</text>
    <circle cx="117" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="117" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">5</text>

    <line x1="142" y1="68" x2="170" y2="68" stroke="#58a6ff" stroke-width="2"/>
    <polygon points="170,63 178,68 170,73" fill="#58a6ff"/>

    <!-- Trạng thái 2: [1], 3, 4, 2, 5 -->
    <rect x="222" y="13" width="26" height="26" rx="4" fill="#1f2937" stroke="#58a6ff" stroke-width="2"/>
    <text x="235" y="26" fill="#58a6ff" text-anchor="middle" dominant-baseline="central">1</text>
    <circle cx="193" cy="56" r="13" fill="#0d1117" stroke="#3fb950" stroke-width="2"/>
    <text x="193" y="56" fill="#3fb950" text-anchor="middle" dominant-baseline="central">3</text>
    <circle cx="209" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="209" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">4</text>
    <circle cx="261" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="261" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">2</text>
    <circle cx="277" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="277" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">5</text>

    <line x1="302" y1="68" x2="330" y2="68" stroke="#58a6ff" stroke-width="2"/>
    <polygon points="330,63 338,68 330,73" fill="#58a6ff"/>

    <!-- Trạng thái 3: [1], 4, 3, 2, 5 -->
    <rect x="382" y="13" width="26" height="26" rx="4" fill="#1f2937" stroke="#58a6ff" stroke-width="2"/>
    <text x="395" y="26" fill="#58a6ff" text-anchor="middle" dominant-baseline="central">1</text>
    <circle cx="353" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="353" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">4</text>
    <circle cx="369" cy="105" r="13" fill="#0d1117" stroke="#3fb950" stroke-width="2"/>
    <text x="369" y="105" fill="#3fb950" text-anchor="middle" dominant-baseline="central">3</text>
    <circle cx="421" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="421" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">2</text>
    <circle cx="437" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="437" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">5</text>

    <line x1="462" y1="68" x2="490" y2="68" stroke="#58a6ff" stroke-width="2"/>
    <polygon points="490,63 498,68 490,73" fill="#58a6ff"/>

    <!-- Trạng thái 4: [1], 4, 2, 3, 5 -->
    <rect x="542" y="13" width="26" height="26" rx="4" fill="#1f2937" stroke="#58a6ff" stroke-width="2"/>
    <text x="555" y="26" fill="#58a6ff" text-anchor="middle" dominant-baseline="central">1</text>
    <circle cx="513" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="513" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">4</text>
    <circle cx="529" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="529" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">2</text>
    <circle cx="581" cy="105" r="13" fill="#0d1117" stroke="#3fb950" stroke-width="2"/>
    <text x="581" y="105" fill="#3fb950" text-anchor="middle" dominant-baseline="central">3</text>
    <circle cx="597" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="597" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">5</text>

    <line x1="622" y1="68" x2="650" y2="68" stroke="#58a6ff" stroke-width="2"/>
    <polygon points="650,63 658,68 650,73" fill="#58a6ff"/>

    <!-- Trạng thái 5: [1], 4, 2, 5, 3 -->
    <rect x="702" y="13" width="26" height="26" rx="4" fill="#1f2937" stroke="#58a6ff" stroke-width="2"/>
    <text x="715" y="26" fill="#58a6ff" text-anchor="middle" dominant-baseline="central">1</text>
    <circle cx="673" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="673" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">4</text>
    <circle cx="689" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="689" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">2</text>
    <circle cx="741" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="741" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">5</text>
    <circle cx="757" cy="56" r="13" fill="#0d1117" stroke="#3fb950" stroke-width="2"/>
    <text x="757" y="56" fill="#3fb950" text-anchor="middle" dominant-baseline="central">3</text>

    <line x1="782" y1="68" x2="810" y2="68" stroke="#58a6ff" stroke-width="2"/>
    <polygon points="810,63 818,68 810,73" fill="#58a6ff"/>

    <!-- Trạng thái 6: [3], 4, 2, 5, 1 -->
    <rect x="862" y="13" width="26" height="26" rx="4" fill="#1f2937" stroke="#3fb950" stroke-width="2"/>
    <text x="875" y="26" fill="#3fb950" text-anchor="middle" dominant-baseline="central">3</text>
    <circle cx="833" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="833" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">4</text>
    <circle cx="849" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="849" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">2</text>
    <circle cx="901" cy="105" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="901" y="105" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">5</text>
    <circle cx="917" cy="56" r="13" fill="#0d1117" stroke="#8b949e" stroke-width="1.5"/>
    <text x="917" y="56" fill="#c9d1d9" text-anchor="middle" dominant-baseline="central">1</text>
  </svg>
</div>

<div class="diagram-caption" style="text-align: center; margin-top: -6px; margin-bottom: 16px;">
  Ô vuông xanh dương là vị trí xuất phát. Vòng tròn xanh lá là người đang thực hiện lượt đổi chỗ.
</div>

Kết thúc $3$ lượt, đứng bên phải người $1$ là **$3$** và bên trái là **$5$**.

---

## Góc nhìn ban đầu

Nếu mô phỏng đúng theo mô tả đề bài với $k \le 5 \times 10^5$, số nguyên tố thứ $5 \times 10^5$ là $p_k \approx 7.3 \times 10^6$. Tổng số lần đổi chỗ lên tới $\sum p_i \approx 1.8 \times 10^{12}$ phép tính, chắc chắn bị **TLE**.

Ta cần tìm quy luật dịch chuyển của một lượt thay vì đổi chỗ từng bước lẻ.

## Phân tích

### 1. Xử lý số nguyên tố thứ $k$

Đề cho $k = 5 \times 10^5$, ta có số nguyên tố thứ $k$ = 7368787. (Các bạn có thể tự tìm ra bằng cách code 1 hàm duyệt số nguyên tố)  

Với giới hạn số nguyên tố này, ta có thể sử dụng sàng số nguyên tố - Eratosthenes để lấy danh sách $p_i.$

### 2. Biểu diễn vòng tròn bằng mảng 

Để thuận tiện cho các phép toán sau này, ta sẽ đánh số các vị trí từ $0$ đến $n - 1$ theo chiều bên phải. 

Ban đầu: 

$$A = [0, 1, 2, \dots, n]$$

Vị trí xuất phát là vị trí $0.$

### 3. Bản chất của mỗi lượt đổi chỗ

Giả sử có 5 người, mảng ban đầu như sau: 

$$[1, 2, 3, 4, 5]$$

#### Tường hợp $p \le n$:

Với p = 2, người ở vị trí xuất phát đổi chỗ với người bên phải liên tiếp 2 lần.  
Ta thu được: 

$$
\begin{gathered}
{[1, 2, 3, 4, 5]} \\[6pt]
\color{#58a6ff}{\Large\Downarrow} \\[6pt]
[2, 3, 1, 4, 5]
\end{gathered}
$$

Ở đây, thay vì nghĩ là ta đang thực hiện phép swap thì hãy nghĩ rằng: 
> Người ở vị trí xuất phát di chuyển sang phải 2 vị trí, những người mà họ đi qua sẽ dịch sang trái 1 vị trí.

Tổng quát, nếu có: 

$$[a_0, a_1, \dots, a_p, \dots]$$

Sau p lần đổi chỗ: 

$$[a_1, a_2, \dots, a_p, a_0, \dots]$$

#### Trường hợp $p \gt n$:

Với p = 5, người ở vị trí xuất phát đổi chỗ với người bên phải liên tiếp 5 lần.  
Ta thu được:

$$
\begin{gathered}
{[1, 2, 3, 4, 5]} \\[6pt]
\color{#58a6ff}{\Large\Downarrow} \\[6pt]
[1, 3, 4, 5, 2]
\end{gathered}
$$

Ở đây, ta nhận thấy: 
> Người ở vị trí xuất phát đã đi hết một vòng và quay lại vị trí ban đầu, nhưng những người còn lại đã xoay vòng một vị trí.

Vì vậy, hãy phân tích: 

$$p = q \cdot n + r$$ 

Trong đó: 
- q: Số vòng trọn vẹn. 
- r: Số lần đổi chỗ còn dư. $(0 \le r \lt n)$

Từ đây, chúng ta chỉ cần xử lý 2 phần này, thay vì thực hiện p phép swap. 

### 4. Công thức xác định vị trí 

Ta xây dựng một hàm như sau: 

<!-- $$F(x, p) = \text{vị trí mới của người đang ở vị trí } x$$ -->

<p style="text-align: center;">
  $F(x, p) =$ vị trí mới của người đang ở vị trí $x$
</p>

Với: 

$$q = \left\lfloor \frac{p}{n} \right\rfloor, \qquad r = p \bmod n$$

#### Trường hợp 1: Người đang ở vị trí 0

$$F(0, p) = r$$ 

#### Trường hợp 2: Người đang ở vị trí khác 0 

Xét ảnh hưởng của q vòng đi trọn vẹn:

$$y = 1 + \bigl((x - 1 - q) \bmod (n - 1)\bigr)$$ 

**Lưu ý:** Cần đảm bảo module không bị âm.  
Sau đó, xét r lần đổi chỗ còn lại: 

$$
F(x, p) = \begin{cases}
y - 1 & y \le r \\
y & y \gt r
\end{cases}
$$

<div class="note-box">
  <span class="note-title">💡 Nhận xét 1: Tính chất chu kỳ trên vòng tròn</span>
  Vì vòng tròn có đúng $n$ người, nếu một người đổi chỗ sang phải liên tiếp $n$ lần thì người đó sẽ đi trọn một vòng và quay về đúng vị trí ban đầu. Do đó, số lần đổi chỗ thực chất ở lượt $i$ chỉ là:
  $$d = p_i \bmod n$$
</div>

<div class="note-box">
  <span class="note-title">💡 Nhận xét 2: Bản chất của một lượt đổi chỗ</span>
  Đánh số các vị trí trên vòng tròn theo chiều ngược kim đồng hồ là $0, 1, \dots, n-1$ (với $0$ là vị trí xuất phát). Khi người ở vị trí $0$ đổi chỗ sang phải $d$ lần ($0 \le d < n$):
  <ul>
    <li>Người ở vị trí $0$ sẽ di chuyển thẳng tới vị trí $d$.</li>
    <li>Những người ở vị trí $1, 2, \dots, d$ lần lượt bị đẩy lùi về vị trí $0, 1, \dots, d-1$.</li>
    <li>Tức là: <b>lấy phần tử đầu mảng (vị trí $0$) và chèn vào vị trí $d$</b>.</li>
  </ul>
</div>

## Hướng làm 

* **Cách 1 (Subtask nhỏ - Mô phỏng mảng thường):**
  * Dùng sàng nguyên tố tìm $k$ số nguyên tố đầu tiên.
  * Ở mỗi lượt, tính $d = p_i \bmod n$, sau đó dịch trái đoạn $[1 \dots d]$ sang $[0 \dots d-1]$ và gán phần tử cũ ở $0$ vào vị trí $d$.
  * **Độ phức tạp:** $O(k \cdot n)$ — chạy tốt khi $n, k \le 5000$, nhưng sẽ TLE với giới hạn lớn.

* **Cách 2 (Full điểm - Cấu trúc dữ liệu `rope` / Cây phân đoạn):**
  * Thao tác *"xóa phần tử ở vị trí $0$ rồi chèn vào vị trí $d$"* chính là thao tác cắt/nối mảng động.
  * Trong C++, thư viện mở rộng `__gnu_cxx::rope<int>` hỗ trợ xóa và chèn tại vị trí bất kỳ trong thời gian $O(\log n)$.
  * **Độ phức tạp:** $O(P \log \log P + k \log n)$ (với $P \approx 7.4 \times 10^6$ là giới hạn sàng nguyên tố), chạy dưới $0.4\text{s}$.

## Code mẫu C++

```cpp
//Made by: orain - CHV BD - Viet Nam
#include <bits/stdc++.h>
using namespace std;

const int MAXPRIME = 7368787;
int n, k, t;
bool is_prime[MAXPRIME + 1];
vector <int> list_prime;

void sieve(){
    for(int i = 2; i <= MAXPRIME; i++){
        is_prime[i] = 1;
    }
    for(int i = 2; i * i <= MAXPRIME; i++){
        if(is_prime[i]){
            for(int j = i * i; j <= MAXPRIME; j += i){
                is_prime[j] = 0;
            }
        }
    }
    for(int i = 2; i <= MAXPRIME; i++){
        if(is_prime[i]){
            list_prime.push_back(i);
        }
    }
}

int f(int x, int p){
    if(x == 0) return p % n;
    int r = p % n, q = p / n;
    int y = 1 + (((x - 1 - q) % (n - 1) + (n - 1)) % (n - 1));
    if(y <= r) y--;
    return y;
}

int rev_f(int x, int p){
    int r = p % n, q = p / n, z = 0;
    if(x < r) z = x + 1;
    else if(x == r) z = 0;
    else if(x > r) z = x;
    int y = 0;
    if(z > 0) y = 1 + ((z - 1 + q) % (n - 1));
    return y;
}

void solve(){
    cin >> n >> k >> t;
    sieve();
    t--;
    for(int i = 0; i < k; i++){
        int p = list_prime[i];
        t = f(t, p);
    }
    int left = (t - 1 + n) % n;
    int right = (t + 1) % n;
    for(int i = k - 1; i >= 0; i--){
        int p = list_prime[i];
        left = rev_f(left, p);
        right = rev_f(right, p);
    }
    cout << right + 1 << ' ' << left + 1 << '\n';
}

int main(){
    solve();
    return 0;
}
```
