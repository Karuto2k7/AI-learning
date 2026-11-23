# Ma trận
## Phụ thuộc tuyến tính và độc lập tuyến tính
- Ở đây chúng ta có 2 hệ phương trình và ma trận tương ứng:

    ### 1. Hệ độc lập tuyến tính
- **Hệ phương trình:**
$$
\begin{cases}
a + b = 0 \\
a + 2b = 0
\end{cases}
$$

- **Ma trận (1) tương ứng** *(cột $a$, cột $b$)*:
$$
\begin{bmatrix}
1 & 1 \\
1 & 2
\end{bmatrix} \tag{1}
$$
*(Hai hàng độc lập tuyến tính với nhau)*

---

### 2. Hệ phụ thuộc tuyến tính
- **Hệ phương trình:**
$$
\begin{cases}
a + b = 0 \\
2a + 2b = 0
\end{cases}
$$

- **Ma trận (2) tương ứng** *(cột $a$, cột $b$)*:
$$
\begin{bmatrix}
1 & 1 \\
2 & 2
\end{bmatrix} \tag{2}
$$
Ta có thể thấy được rằng ở ma trận 2 ta có thể lấy hàng 1 * 2 sẽ được hàng 2 còn đối với ma trận 1 thì ta không thể biến đổi để 2 hàng có thể bằng nhau được<br>
$\Rightarrow$ Ma trận độc lập tuyến tính là ma trận mà các hàng không thể biến đổi để hàng này bằng hàng kia, còn phụ thuộc tuyến tính là có thể biến đổi để hàng này có thể bằng hàng kia<br>
- Ma trận có thể biến đổi bằng cách cộng trừ hai hàng với nhau, hàng này có thể nhân với một số, ví dụ như $$h_2=2h_1-h2$$
Một cách giải thích khác:

Giả dụ với ma trận như sau:
$$
\begin{bmatrix}
a & b \\
c & d \\
\end{bmatrix}
$$
Một ma trận trên được gọi là phụ thuộc tuyến tính khi:
$$
\begin{bmatrix}
a&b
\end{bmatrix} \cdot k = \begin{bmatrix} c&d \end{bmatrix}
$$
$\Rightarrow$ điều đó có nghĩa là 
$$
a \cdot k = c \\
b \cdot k =d
$$
Điều đó cũng tương dương với
$$
\frac{c}{a} = \frac{d}{b} = k
$$
tức $a \cdot d = b \cdot c$ hay $ a \cdot c - b \cdot d = 0 \ (3)$
Từ (3) ta cũng có thể suy ra được rằng hệ này có phụ thuộc tuyến tính hay không bằng cách lấy
$ a \cdot c - b \cdot d $ nếu  hệ $= 0$ thì hệ này phụ thuộc tuyến tính còn nếu hệ $\neq 0$ thì hệ này đôc lập tuyến tính

## Định thức
Có 2 cách tính định thức
- Cách 1: Sử dụng công thức thuần túy:
$$
\begin{bmatrix}
1 & 0 & 1 \\
0 & 1 & 0 \\
3 & 3 & 3
\end{bmatrix}
$$
Ta có thể tính bằng cách như sau:
$$
1 \cdot 1 \cdot3 + 0 \cdot 3 \cdot 1 +0 \cdot 0 \cdot 3 - 1 \cdot 1 \cdot 3 - 0 \cdot 0 \cdot 3 - 0 \cdot 3 \cdot 1 - 0 \cdot 0 \cdot 3  
$$

Ngoài ra ta có thể  tính định thức bằng cách biến hệ phương trình bằng cách biến ma trận thành ma trận có tam giác trên hoặc tam giác dưới sau đó chỉ việc nhân với 0

- **Ma trận tam giác trên (Upper Triangular Matrix):** Các phần tử phía dưới đường chéo chính đều bằng 0.
$$
U = \begin{bmatrix}
a_{11} & a_{12} & a_{13} \\
0 & a_{22} & a_{23} \\
0 & 0 & a_{33}
\end{bmatrix}
$$
Khi đó, định thức bằng tích các phần tử trên đường chéo chính:
$$
\det(U) = a_{11} \cdot a_{22} \cdot a_{33}
$$

- **Ma trận tam giác dưới (Lower Triangular Matrix):** Các phần tử phía trên đường chéo chính đều bằng 0.
$$
L = \begin{bmatrix}
a_{11} & 0 & 0 \\
a_{21} & a_{22} & 0 \\
a_{31} & a_{32} & a_{33}
\end{bmatrix}
$$
Định thức cũng bằng tích các phần tử trên đường chéo chính:
$$
\det(L) = a_{11} \cdot a_{22} \cdot a_{33}
$$
# Hoán đổi ma trận
![](Vector)




