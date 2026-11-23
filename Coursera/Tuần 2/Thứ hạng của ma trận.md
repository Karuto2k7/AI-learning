Trong thực tế, một trong những ứng dụng của thứ hạng trong ma trận là trong việc nén hình ảnh, bằng cách sử dụng SVD, tức là phân hủy các giá trị đơn lẻ, làm giảm đi thứ hạng của các giá trị trong hình ảnh, 
# Xác định thứ hạng của ma trận 
Ta có thể xác định thứ hạng của một hệ phương trình bằng cách xác định những mẩu thông tin mà nó có thể dưa ra được, tức là những giá trị có thể xác định được 
- Ví dụ:
$$
\begin{cases}
a+b=0 \\
2a+b=0
\end{cases}
$$
Ta có thể xác định được phương trình cho ta 2 mẩu thông tin, vậy nên thứ hạng của hệ phương trình này bằng 2.

> [!warning] Lưu ý
> Việc thứ hạng của phương trình trên bằng 2 không đồng nghĩa với việc tất cả các hệ phương trình khác đều có thứ hạng tối đa bằng 2, thứ hạng tối đa của hệ phương trình đó bằng số mẩu thông tin có thể tính được 

Ta có thể biểu diễn bằng biểu đồ như sau:

```_vector
A=(0,0)
A
```

$$
\begin{cases}
a+b=0 \\
2a+2b=0
\end{cases}
$$

Ta có thể thấy được rằng ta phương trình này có 2 phương trình chỉ đưa cho ta được 1 mẩu thông tin, vậy nên thứ hạng của hệ phương trình này là 1

Phương trình trên được biểu diễn như sau
```_graph
x+y=0
```
$$
\begin{cases}
0a+0b=0\\
0a+0b=0
\end{cases}
$$
Phương trình này không đưa cho ta được mẩu thông tin nào cả, vậy nên thứ hạng của hệ phương trình này là 0
Phương trình trên được biểu diễn như sau:
```_graph
A =(0;0)
```
Để tìm thứ hạng của ma trận ta cần phải biến đổi để có thể ra được ma trận,  sau đó dựa vào số hàng có giá trị =1 để xác định thứ hạng
# Phương pháp guass
Ta có thể sử dụng phương pháp guass bằng cách cộng trừ các hàng, biến đổi các hàng thành dạng 
$$
\left[
\begin{array}{ccc|c}
1 & 0 & 0 & b_1 \\
0 & 1 & 0 & b_2 \\
0 & 0 & 1 & b_3
\end{array}
\right]
$$
Với $b_n$ lần lượt là các giá trị của hàm
> [!notice] Ghi chú:
> Trong trường hợp gặp các trường hợp như sau 
> $$
\left[
\begin{array}{ccc|c}
1 & 0 & 0 & b_1 \\
0 & 1 & 0 & b_2 \\
0 & 0 & 0 & 0
\end{array}
\right]
> $$
> Hoặc trường hợp như
> $$
\left[
\begin{array}{ccc|c}
1 & 0 & 0 & b_1 \\
0 & 1 & 0 & b_2 \\
0 & 0 & 0 & b_3
\end{array}
\right]
>$$
Thì cũng dừng lo lằng, đây là 2 trường hợp lần lượt là có vô số nghiệm hoặc vô nghiệm nếu gặp phải trong quá trình tính ra


