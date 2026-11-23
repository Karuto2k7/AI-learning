>[!info] Gợi lại kiến thức
>Như ở  Tuần 1, ta đã được biết được về phương trình có bản mô hình hóa học máy có dạng như sau
>$$ \begin{aligned} w_1 x_1^{(1)} + w_2 x_2^{(1)} + \cdots + w_n x_n^{(1)} + b &= y^{(1)} \\ w_1 x_1^{(2)} + w_2 x_2^{(2)} + \cdots + w_n x_n^{(2)} + b &= y^{(2)} \\ \vdots \quad\ \ \ \ \ \ \vdots \quad\ \ \ \ \ \ \ \ \ \vdots \quad\ \ \ \ \ \ \vdots \quad\ \ \ &\ \ \vdots \\ w_1 x_1^{(m)} + w_2 x_2^{(m)} + \cdots + w_n x_n^{(m)} + b &= y^{(m)} \end{aligned} $$
>Hay còn được viết gọn dưới dạng: 
>$$
>w \cdot x + b = \hat{y}
>$$
>Ta cũng có được biết rằng học máy cho phép chúng ta giải quyết các vấn đề này về dữ liệu bằng cách đưa ra các dự đoán về y cho bất kỳ tâp giá trị x nào
>==🔴Tuy nhiên ta cũng được biết rằng việc làm này cũng chỉ đưa ra được một kết quả xấp xỉ trong các dữ liệu thực tế với các mô hình tuyến tính vởi vì có nhiều trường hợp mối liên hệ giữa dữ liệu đầu vào và dữ liệu đầu ra là phi tuyến tính==

# Mô hình mạng nơ-ron (neural)
- Một trong những mô hình máy học được dùng để biểu diễn các hệ thống phi tuyến tính là mô hình neural  
- Một điều khá hay của nó là nó thực sự chỉ là một tập hợp lớn của các mô hình tuyến tính 
- Đôi khi mô hình này cũng sẽ được biểu diễn theo chiều đọc
![[Drawing 2026-10-11 10.32.19.excalidraw]]
Nguyên lý của mạng nerual hoạt động như sau: Khi ta cho các dữ liệu đầu vào cho các mạng nơ-ron, các mạng này sẽ tạo ra một output qua các phương trình nó mang theo (tất cả các mạng nơ-ron này đều sẽ thực hiện một công biệc tương tự), sau đó các kết quả đầu ra (output) này sẽ được đưa vào các nơ-ron khác cho đến khi ta có được kết quả mong muốn