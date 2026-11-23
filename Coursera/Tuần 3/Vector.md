 # Vector

## 1. Khái niệm và Biểu diễn Vector

### 1.1. Khái niệm cơ bản
> [!Note]
> Vector là một đại lượng có cả **độ lớn (độ dài)** và **hướng**, xác định bởi điểm đầu và điểm cuối.  
> Ký hiệu vector thường dùng là $\vec{x}$ hoặc $\mathbf{x}$.

- **Biểu diễn hình học:** Là một đoạn thẳng có mũi tên chỉ hướng từ điểm đầu đến điểm cuối.
  - Ta có thể xác định góc $\theta$ của vector theo trục tọa độ dựa vào:
    $$\tan(\theta) = \frac{\text{đối}}{\text{kề}} \implies \theta = \arctan\left(\frac{\text{đối}}{\text{kề}}\right)$$
  - Độ dài (độ lớn) của vector được tính bằng căn bậc hai của tổng bình phương các cạnh thành phần (định lý Pythagoras).

### 1.2. Biểu diễn đại số
Vector có thể được biểu diễn dưới hai dạng ma trận:
- **Vector hàng (Row vector):**
  $$x = \begin{pmatrix} x_1 & x_2 & \dots & x_n \end{pmatrix}$$
- **Vector cột (Column vector):**
  $$x = \begin{pmatrix} x_1 \\ x_2 \\ \vdots \\ x_n \end{pmatrix}$$

---

## 2. Các phép toán cơ bản trên Vector

### 2.1. Phép chuyển vị (Transpose)
Ta có thể hoán đổi vector từ hàng dọc (cột) sang hàng ngang và ngược lại bằng phép chuyển vị (ký hiệu là $T$):

- Chuyển từ vector cột sang vector hàng:
  $$\begin{pmatrix} 2 \\ 3 \\ 4 \end{pmatrix}^T = (2, 3, 4)$$
- Chuyển từ vector hàng sang vector cột:
  $$(2, 3, 4)^T = \begin{pmatrix} 2 \\ 3 \\ 4 \end{pmatrix}$$

> [!Tip]
> Phép chuyển vị cũng áp dụng tương tự cho ma trận. Khi chuyển vị, hàng sẽ biến thành cột:
> $$\begin{bmatrix} 1 & 2 \\ 2 & 3 \\ 3 & 4 \end{bmatrix}^T = \begin{bmatrix} 1 & 2 & 3 \\ 2 & 3 & 4 \end{bmatrix}$$
> Ma trận ban đầu có kích thước $3 \times 2$ sau khi chuyển vị sẽ trở thành kích thước $2 \times 3$.

### 2.2. Phép cộng và trừ Vector
Cộng hoặc trừ hai vector cùng kích thước bằng cách cộng/trừ từng phần tử tương ứng theo các trục tọa độ.

- **Ví dụ:** Cho hai vector $u = (1, 3)$ và $v = (4, 1)$:
  - **Phép cộng:**
    $$u + v = (1 + 4, 3 + 1) = (5, 4)$$
  - **Phép trừ:**
    $$u - v = (1 - 4, 3 - 1) = (-3, 2)$$

### 2.3. Phép nhân Vector

#### a. Nhân từng phần tử (Element-wise / Hadamard Product)
Thực hiện nhân các phần tử ở vị trí tương ứng giữa hai vector:
- **Ví dụ:** Cho $u = (2, 3, 4)$ và $v = (4, 5, 6)$:
  $$u \odot v = \begin{pmatrix} 2 \cdot 4 \\ 3 \cdot 5 \\ 4 \cdot 6 \end{pmatrix} = (8, 15, 24)$$

#### b. Tích vô hướng (Dot Product)
Tích vô hướng của hai vector là tổng của tích các phần tử tương ứng (kết quả là một số vô hướng - scalar):
$$u \cdot v = u_1 v_1 + u_2 v_2 + \dots + u_n v_n = \sum_{i=1}^{n} u_i v_i$$

---

## 3. Độ dài và Chuẩn của Vector (Vector Norms)

### 3.1. Chuẩn $L_1$ (Manhattan Norm)
- **Định nghĩa:** Là tổng các giá trị tuyệt đối của các phần tử thành phần trong vector.
- **Công thức:**
  $$\|x\|_1 = |x_1| + |x_2| + \dots + |x_n| = \sum_{i=1}^{n} |x_i|$$

### 3.2. Chuẩn $L_2$ (Euclidean Norm)
- **Định nghĩa:** Là căn bậc hai của tổng bình phương các phần tử thành phần trong vector (chính là khoảng cách Euclidean từ gốc tọa độ đến điểm).
- **Công thức:**
  $$\|x\|_2 = \sqrt{\sum_{i=1}^{n} x_i^2} = \sqrt{x_1^2 + x_2^2 + \dots + x_n^2}$$

### 3.3. Mối quan hệ giữa Chuẩn $L_2$ và Tích vô hướng
Chuẩn $L_2$ của một vector chính là căn bậc hai của tích vô hướng của vector đó với chính nó:
$$\|u\|_2 = \sqrt{u \cdot u} = \sqrt{\sum_{i=1}^{n} u_i^2}$$

- **Ví dụ:** Cho $u = (2, 3)$:
  $$u \cdot u = 2 \cdot 2 + 3 \cdot 3 = 4 + 9 = 13$$
  $$\implies \|u\|_2 = \sqrt{u \cdot u} = \sqrt{13}$$

---

## 4. Mối quan hệ giữa Góc và Tích vô hướng

>[!note]  Mở đầu ta xét 2 vector 
>$u=(6,2)$ và $v=(-1,3)$ ta có được biểu đồ như sau
>
>![[geogebra-export.svg]]
>Khi ta nhân tích vô hướng của 2 vector này với nhau ta thu vược kết quả bằng 0 $$\begin{pmatrix}6&2\end{pmatrix}\cdot\begin{pmatrix}-1\\3\end{pmatrix}=0$$
>Ta nói ⇔ $\langle u, v \rangle=0$
> ⇒ Khi ta nhân 2 vector vuông góc với nhau ta nhận được giá trị bằng 0
> 

Ta đã có Tích vô hướng của các góc 
- $0\degree$ là $\langle u,u \rangle = |u|^2$ 
- $90\degree$ là $\langle u,v\rangle = |u|\cdot |v|$
Vậy còn với một góc bất kỳ không nằm trong 2 trường hợp trên thì sao
Ta sẽ được công thức là: $\langle u,v\rangle=|u’|\cdot |v’| = |u|\cdot |v| \cdot \cos(\theta)$ 
>[!Note] Ảnh hưởng của giá trị âm dương đến góc của hai vector
>- Ta có thể xét với 2 vector và các góc tương ứng của nó, nếu giá trị $\theta > 90 \degree$ thì tích của hai vector sẽ luôn luôn âm, còn nếu $\theta <90\degree$ thì góc của nó sẽ luôn luôn dương
>- Sở dĩ có được điều đó là do cách chiếu, đối với góc lớn hơn $90\degree$ ta sẽ luôn luôn chiếu với đường thẳng đối diện nó còn đối với trường hợp còn lại thì ta luôn chiếu với chính đường thẳng đó
>  ![[Pasted image 20261107033739.png]]


# Nhân một vector với 1 ma trận
- Ta có thể nhân một vector với một ma trận lại với nhau
- Một ví dụ như ta co một hệ phương trình bậc 3 thì các phần số có trong phương trình sẽ là 1 kết quả và các hệ số x,y,z là 1 vector 
- Kết quả của phép nhân này sẽ là 1 ma trận
>[!caution] Lưu ý:
>- Số lượng thành phần có trong 1 vector phải bằng số cột của 1 ma trận
>- Số lượng hàng đầu ra của 1 ma trận ban đầu phải bằng số lượng ma trận của hàng kết quả
