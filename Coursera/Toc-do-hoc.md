# Tốc độ học (learning rate)

## Mô phỏng tương tác

Mở [Truc-quan-learning-rate.html](Truc-quan-learning-rate.html) bằng trình duyệt. Trang hoạt động ngoại tuyến, không cần cài thư viện. Nếu Obsidian chỉ hiển thị mã HTML, mở file bằng trình duyệt từ Finder.

Mô phỏng nối từ kiến thức trong ghi chú **Hệ phương trình**, **Vector**, và **Động lực thúc đẩy học máy**.

## Từ giải phương trình sang học từng bước

Ta đã biết mô hình:

$$\hat y = wx + b$$

- Khi **dự đoán**, đã biết $w,b$, đưa $x$ vào để tính $\hat y$.
- Khi **huấn luyện**, đã có các cặp $x,y$, cần tìm $w,b$ để dự đoán bớt sai.

Trong mô phỏng, giữ $b=0$ và dùng ba điểm $(-1,-2),(0,0),(1,2)$. Ta biết nghiệm tốt nhất là $w=2$, nhưng cố tình bắt đầu từ $w=-2$ để xem máy sửa như thế nào.

Mức sai được đo bằng trung bình bình phương sai số (MSE):

$$L(w)=\frac{(-w+2)^2+0^2+(w-2)^2}{3}=\frac23(w-2)^2$$

## Tốc độ học là hệ số nhân vào tín hiệu sửa

$$w_{\text{mới}}=w_{\text{cũ}}-\alpha\,g$$

Trong đó:

- $g$ là **gradient**: ở bài một tham số này, đó là độ dốc của loss theo $w$, không phải độ dốc của đường dự đoán theo $x$.
- Dấu trừ chọn hướng ngược gradient, tức hướng giảm loss tại vị trí hiện tại với bước đủ nhỏ.
- $\alpha$ là **learning rate**: hệ số điều chỉnh mức sửa mỗi bước.

**Không phải mỗi bước luôn dài bằng $\alpha$.** Độ lớn bước sửa là $\alpha |g|$. Gradient lớn thì bước lớn; gradient nhỏ thì bước nhỏ, dù learning rate giữ nguyên.

Ví dụ ở điểm bắt đầu:

$$g=\frac43(w-2)=\frac43(-2-2)=-\frac{16}{3}$$

Chọn $\alpha=0.3$:

$$w_{\text{mới}}=-2-0.3\times\left(-\frac{16}{3}\right)=-0.4$$

Loss giảm từ khoảng $10.6667$ xuống $3.84$. Máy chưa biết ngay đáp án, nhưng đã sửa đúng hướng.

## Nối với vector

Khi học cả $w$ và $b$:

$$\boldsymbol\theta=\begin{pmatrix}w\\b\end{pmatrix},\qquad
\boldsymbol\theta_{\text{mới}}=\boldsymbol\theta_{\text{cũ}}-\alpha\nabla L$$

Đây là phép nhân vector với một số rồi trừ vector mà ta đã học. Gradient cho hướng và độ lớn tín hiệu; learning rate co hoặc giãn vector cập nhật.

## Điều cần nhớ

- **Quá nhỏ:** tiến được nhưng có thể cần rất nhiều bước.
- **Phù hợp:** tiến nhanh về vùng có loss thấp.
- **Quá lớn:** có thể nhảy qua lại hoặc càng lúc càng xa nghiệm.
- Nhảy qua nghiệm chưa chắc là phân kỳ: phải xem các bước có gần nghiệm hơn không.
- Không có learning rate tốt nhất cho mọi dữ liệu. Các con số trong mô phỏng chỉ minh họa bài toán cụ thể này.
- Learning rate không phải tốc độ CPU, số giây mỗi bước hay số vòng học.
- $w,b$ là **parameters** được học; $\alpha$ là **hyperparameter** do người huấn luyện chọn.

Nguồn: [Google Machine Learning Crash Course — Hyperparameters](https://developers.google.com/machine-learning/crash-course/linear-regression/hyperparameters?hl=vi).
