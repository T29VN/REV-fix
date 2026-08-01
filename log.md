



Dưới đây là bản dịch đầy đủ nội dung email phản biện sang tiếng Việt, giữ nguyên cấu trúc và ý nghĩa của bản gốc. fileciteturn0file1

---

**Kính gửi Vũ Quỳnh Nga,**

Chúng tôi đã đưa ra quyết định đối với bản thảo mà bà đã gửi tới **REV Journal on Electronics and Communications**, có tiêu đề:

**“Ước lượng hướng đến của tín hiệu tương quan sử dụng mô hình lai CNN–Mamba”**  
(*Direction-of-Arrival Estimation for Coherent Signals Using a CNN–Mamba Hybrid Model*)

Quyết định của chúng tôi là:

## **Chấp nhận với các sửa đổi bắt buộc**

Bà có hai tháng để hoàn thành việc chỉnh sửa và gửi lại bản thảo đã sửa đổi.

Vui lòng bảo đảm rằng tất cả các vấn đề được các phản biện nêu ra đã được giải quyết đầy đủ; viết một thư phản hồi mô tả tất cả những chỉnh sửa mà bà đã thực hiện, đồng thời trình bày lập luận phản biện đối với những nhận xét mà bà không đồng ý; sau đó gửi bản thảo đã chỉnh sửa cùng với thư phản hồi.

Sau đây là hướng dẫn gửi bản thảo đã chỉnh sửa và thư phản hồi:

1. Nhấp vào đường dẫn gửi bài bên dưới.
2. Đăng nhập vào hệ thống của tạp chí bằng tên người dùng của bà.
3. Cuộn trang xuống phần **Editor Decision** — Quyết định của biên tập viên.
4. Tại dòng **Upload Author Version**, chọn một tệp, sau đó nhấp **Upload** để tải bản thảo đã chỉnh sửa của bà lên.
5. Tại dòng **Notify Editor**, nhấp vào biểu tượng email để mở công cụ gửi email của hệ thống. Viết email thông báo cho biên tập viên và đính kèm thư phản hồi vào email này, sau đó nhấp **Send**.

- **Đường dẫn gửi bài:** `{$submissionReviewUrl}`
- **Tên người dùng của bà:** `{$authorUsername}`

Trân trọng,

**Van-Phuc Hoang**  
Trường Đại học Kỹ thuật Lê Quý Đôn  
phuchv@mta.edu.vn

Trân trọng,

**Hoàng Văn Phúc, Phó Giáo sư**

---

**Tổng biên tập kỹ thuật, Tạp chí REV JEC**  
**Viện trưởng, Viện Tích hợp Hệ thống**  
Trường Đại học Kỹ thuật Lê Quý Đôn  
Số 236 đường Hoàng Quốc Việt, Hà Nội, Việt Nam  

Điện thoại: +84-96-476-4546  
Email: phuchv@lqdtu.edu.vn; hoangphuc.uec@gmail.com  
URL: https://isi.lqdtu.edu.vn/staff/262

---

# Phản biện A

## 1.a. Chất lượng trình bày: Tiếng Anh

**Chấp nhận được**

## 1.b. Chất lượng trình bày: Phát biểu bài toán

**Rõ ràng**

## 1.c. Chất lượng trình bày: Tổng quan các công trình nghiên cứu liên quan

**Đầy đủ**

## 1.d. Chất lượng trình bày: Thảo luận về các kết quả thu được

**Tốt**

## 2. Đóng góp khoa học — đóng góp mới hoặc có tính mới

**Chấp nhận được, khi so sánh với các tạp chí ISI khác**

## 3. Tầm quan trọng của chủ đề: Liên quan đến đóng góp tri thức

**Rất quan trọng**

## 4. Mức độ am hiểu: Xác định chuyên môn của phản biện đối với chủ đề của bản thảo

**Chuyên gia**

## Quyết định

**Chấp nhận với các sửa đổi bắt buộc**

## Nhận xét tổng thể và khuyến nghị dành cho tác giả

Bản thảo đã được cải thiện. Tuy nhiên, tôi vẫn nhận thấy một số vấn đề cần được giải quyết:

### 1.

Trong Công thức (12), phát biểu:

> “Thay thế các Công thức (5) và (6)”

có vẻ không chính xác. Nội dung này có phải nên tham chiếu đến Công thức (10) hay không?

### 2.

Các tác giả nên kiểm tra cẩn thận tất cả các công thức và bảo đảm rằng mọi ký hiệu được sử dụng đều được định nghĩa rõ ràng ngay khi xuất hiện lần đầu.

### 3.

Kiến trúc của mô-đun Mamba — hoặc mô hình không gian trạng thái, SSM — cần được minh họa bằng một sơ đồ để nâng cao khả năng đọc và hiểu nội dung.

### 4.

Các tác giả cần giải thích cách áp dụng các Công thức (20) và (21) trong những trường hợp có nhiều hơn hai nguồn tín hiệu.

### 5.

Tôi không tìm thấy bất kỳ sự so sánh nào với các phương pháp ước lượng DOA tiên tiến nhất hiện nay — state-of-the-art, SOTA.

Những so sánh như vậy là cần thiết để chứng minh hiệu quả của phương pháp được đề xuất.

### 6.

Trong thư phản hồi, các tác giả viết:

> “Trong bản thảo đã chỉnh sửa, chúng tôi đã bổ sung MUSIC làm một phương pháp cơ sở bổ sung trong Hình 7 và Hình 8. Các kết quả xác nhận rằng mô hình CNN–Mamba được đề xuất luôn vượt trội hơn MUSIC, đặc biệt trong điều kiện tín hiệu tương quan, khi ma trận hiệp phương sai mẫu bị suy giảm hạng — một hạn chế đã được biết đến của các phương pháp không gian con và cần sử dụng kỹ thuật làm trơn không gian để khắc phục.”

Tuy nhiên, tôi không tìm thấy bất kỳ kết quả nào của MUSIC hoặc các phương pháp cơ sở khác trong Hình 7 và Hình 8 của bản thảo đã chỉnh sửa.

Do đó, nội dung phản hồi này có vẻ không nhất quán với bản thảo và có thể cho thấy đã xảy ra lỗi trong quá trình chỉnh sửa. Vui lòng kiểm tra cẩn thận vấn đề này.

Tôi cũng đề nghị các tác giả kiểm tra lại những phản hồi khác để bảo đảm rằng tất cả những chỉnh sửa được tuyên bố là đã thực hiện thực sự đã được đưa vào bản thảo.

### 7.

Cận dưới Cramér–Rao — **Cramér–Rao Lower Bound, CRLB** — cần được bổ sung làm chuẩn lý thuyết để đánh giá hiệu năng ước lượng DOA.

---

# Phản biện B

## 1.a. Chất lượng trình bày: Tiếng Anh

**Chấp nhận được**

## 1.b. Chất lượng trình bày: Phát biểu bài toán

**Rõ ràng**

## 1.c. Chất lượng trình bày: Tổng quan các công trình nghiên cứu liên quan

**Tương đối đầy đủ**

## 1.d. Chất lượng trình bày: Thảo luận về các kết quả thu được

**Tốt**

## 2. Đóng góp khoa học — đóng góp mới hoặc có tính mới

**Chấp nhận được, khi so sánh với các tạp chí ISI khác**

## 3. Tầm quan trọng của chủ đề: Liên quan đến đóng góp tri thức

**Trung bình**

## 4. Mức độ am hiểu: Xác định chuyên môn của phản biện đối với chủ đề của bản thảo

**Chuyên gia**

## Quyết định

**Chấp nhận với các sửa đổi bắt buộc**

## Nhận xét tổng thể và khuyến nghị dành cho tác giả

Một số phản hồi của các tác giả vẫn chưa giải quyết đầy đủ, hoặc thậm chí chưa đáp ứng được về mặt căn bản, những mối quan ngại cốt lõi của phản biện:

### Thứ nhất

Việc chỉ đơn thuần so sánh mô hình lai được đề xuất với một mô hình CNN cơ sở nhỏ hơn và đơn giản hơn không chứng minh được rằng mức cải thiện hiệu năng là do kiến trúc Mamba mang lại một cách riêng biệt, thay vì chỉ do số lượng tham số tăng lên.

Các tác giả phải thiết kế và đánh giá một mô hình CNN thuần túy mở rộng, có số lượng tham số và độ sâu tương đương, nhằm tách biệt và xác định chính xác những lợi ích do bộ mã hóa Mamba mang lại.

### Thứ hai

Việc loại bỏ các mô hình chuẩn học sâu hiện đại — chẳng hạn như LSTM hoặc Transformer — với lý do rằng chúng:

> “nằm ngoài phạm vi của nghiên cứu hiện tại”

là không thể chấp nhận được.

Các tác giả phải triển khai và mô phỏng ít nhất một mô hình chuẩn xử lý chuỗi phổ biến trong cùng điều kiện bộ dữ liệu của nghiên cứu, nhằm xác thực những tuyên bố về ưu thế độ chính xác và độ phức tạp của Mamba thông qua việc so sánh dữ liệu trực tiếp.

### Cuối cùng

Việc viện dẫn:

> “chi phí tính toán cao của các lần huấn luyện lặp lại”

không thể được sử dụng để biện minh cho việc bỏ qua các đại lượng đo phương sai thống kê.

Đối với một bộ dữ liệu mô phỏng, các tác giả phải thực hiện ít nhất từ **5 đến 10 lần huấn luyện và kiểm thử độc lập**, sau đó bổ sung các giới hạn độ lệch chuẩn chính thức — **standard deviation, std** — cho tất cả các giá trị sai số được liệt kê trong **Bảng VI và Bảng VII**.







# Đoạn nên dùng trong bản thảo Trả lời A-1

Thay phần từ câu:

> Since the system is implemented on a digital computer...

đến trước Công thức (13) bằng đoạn sau:

> Since the model is implemented on a digital computer, the continuous-time state equation must be discretized. Using the first-order Taylor approximation with a discrete time step \(\Delta\), we obtain
>
\[
 h(t+\Delta)\approx h(t)+\Delta h'(t).
 \tag{11}
\]
>
> Substituting the state equation \(h'(t)=Ah(t)+Bx(t)\) from Eq. (10) into Eq. (11), we obtain the following first-order approximation:
>
> \[
h(t+\Delta)
\approx
\left(I+\Delta A\right)h(t)+\Delta Bx(t),
\tag{12}
 \]
>
> where (I) denotes the identity matrix with the same dimension as (A), and \(\Delta\) is the discrete time step mapped from the input through trainable parameters.
>
> Equation (12) provides an intuitive first-order illustration of the discretization process. In the Mamba architecture, the continuous-time SSM is more accurately discretized using the following matrix-exponential mapping:
>
>\[
\begin{cases}
\overline{A}=\exp(\Delta A),\\
\overline{B}=(\Delta A)^{-1}
\left[\exp(\Delta A)-I\right]\Delta B.
\end{cases}
\tag{13}
\]

Sau đó giữ phần còn lại của bản thảo.


## Cần sửa thêm một lỗi nhỏ ngay bên dưới (khả năng cái này để A2)

Công thức (14) hiện viết:

\[
h'(t)=\overline A h(t-1)+\overline Bx(t).
\]

Vế trái không nên là \(h'(t)\), vì đây đã là phương trình rời rạc, không còn là đạo hàm. Nên sửa thành:

\[
\begin{cases}
h(t)=\overline A h(t-1)+\overline Bx(t),\\
y(t)=Ch(t).
\end{cases}
\tag{14}
\]

Hoặc chặt chẽ hơn về ký hiệu rời rạc:

\[
\begin{cases}
h_k=\overline A h_{k-1}+\overline Bx_k,\
y_k=Ch_k.
\end{cases}
\]

Tôi nghiêng về phương án \(h_k,x_k,y_k\), nhưng để giảm số lượng thay đổi trong bài, dùng (h(t)) vẫn chấp nhận được.

## Nội dung viết trong response letter

> **Comment A.1:**
> In Eq. (12), the statement “Substituting equations (5) and (6)” appears to be incorrect. Should this refer to Eq. (10) instead?
>
> **Response:**
> Thank you for identifying this cross-reference error. The reviewer is correct. Equation (12) is obtained by substituting the continuous-time state equation \(h'(t)=Ah(t)+Bx(t)\) in Eq. (10) into the first-order Taylor approximation in Eq. (11), rather than by substituting Eqs. (5) and (6).
>
> We have corrected the sentence to read:
>
> “Substituting the state equation \(h'(t)=Ah(t)+Bx(t)\) from Eq. (10) into Eq. (11), we obtain the following first-order approximation.”
>
> For mathematical clarity, we have also replaced the equality signs in Eqs. (11)–(12) with approximation signs and replaced the scalar (1) in \((1+\Delta A)\) with the identity matrix \(I\). In addition, we clarified that Eq. (12) provides a first-order illustration of the discretization process, whereas the matrix-exponential mapping in Eq. (13) is the more accurate discretization adopted by the Mamba architecture.
>
> The corresponding text and Eqs. (11)–(13) have been revised in Section 2.2 of the manuscript.

## Bản dịch câu trả lời

> **Phản hồi:**
> Xin cảm ơn phản biện đã chỉ ra lỗi tham chiếu này. Nhận xét của phản biện là chính xác. Công thức (12) được suy ra bằng cách thay phương trình trạng thái thời gian liên tục \(h'(t)=Ah(t)+Bx(t)\) trong Công thức (10) vào phép xấp xỉ Taylor bậc nhất trong Công thức (11), chứ không phải bằng cách thay các Công thức (5) và (6).
>
> Chúng tôi đã sửa câu này thành:
>
> “Thay phương trình trạng thái \(h'(t)=Ah(t)+Bx(t)\) từ Công thức (10) vào Công thức (11), ta thu được phép xấp xỉ bậc nhất sau.”
>
> Để bảo đảm tính rõ ràng về mặt toán học, chúng tôi cũng đã thay các dấu bằng trong Công thức (11)–(12) bằng dấu xấp xỉ và thay số vô hướng (1) trong \((1+\Delta A)\) bằng ma trận đơn vị (I). Ngoài ra, chúng tôi đã làm rõ rằng Công thức (12) chỉ minh họa rời rạc hóa theo xấp xỉ bậc nhất, trong khi ánh xạ ma trận mũ ở Công thức (13) là dạng rời rạc hóa chính xác hơn được kiến trúc Mamba sử dụng.
>
> Phần văn bản tương ứng và các Công thức (11)–(13) đã được chỉnh sửa tại Mục 2.2 của bản thảo.


# Phân tích các vấn đề của A-2
Tôi đã lưu vào bộ nhớ hai việc bạn đã hoàn thành:

* Đã xử lý yêu cầu **A.1**.
* Đã bỏ dấu phẩy ở (h'(t)) trong Công thức (14), đổi thành (h(t)).

Lưu ý: tệp PDF hiện được tải lên vẫn là phiên bản trước những chỉnh sửa mới nhất. Vì vậy, tôi rà soát dựa trên nội dung PDF hiện có, đồng thời coi A.1 và Công thức (14) là đã được bạn sửa theo thông tin vừa cung cấp. 

## Kết luận thu hẹp phạm vi

Sau khi rà soát, những công thức **thực sự cần sửa hoặc xác minh để sửa** là:

\[
\boxed{(3),\ (16),\ (17),\ (18),\ (19),\ (20),\ (21),\ (22)}
\]

Ngoài ra, phần văn bản dẫn đến Công thức **(6)** và **(9)** cũng cần chỉnh một câu, nhưng bản thân cấu trúc hai công thức này không cần thay đổi lớn.

---

## 1. Công thức (3): thiếu ký hiệu chuyển vị

### Dạng hiện tại

Vector lái đang được viết dưới dạng:

\[
a(\theta_k)=
\left[
1\quad
e^{-j2\pi\frac{d}{\lambda}\sin\theta_k}
\quad\cdots\quad
e^{-j2\pi\frac{d}{\lambda}(M-1)\sin\theta_k}
\right].
\]

Ngay phía trước, ma trận lái được định nghĩa:

\[
A=[a(\theta_1),a(\theta_2),\ldots,a(\theta_K)]
\]

và (A) có kích thước (M\times K). Vì mỗi (a(\theta_k)) là một **cột** của (A), nó phải có kích thước (M\times1).

### Cách sửa

Thêm chuyển vị:

\[
a(\theta_k)=
\left[
1\quad
e^{-j2\pi\frac{d}{\lambda}\sin\theta_k}
\quad\cdots\quad
e^{-j2\pi\frac{d}{\lambda}(M-1)\sin\theta_k}
\right]^T
\in\mathbb C^{M\times1}.
\tag{3}
\]

Đây là lỗi thực sự cần sửa. Nếu không có (T), biểu thức trong ngoặc được hiểu theo quy ước thông thường là vector hàng \(1\times M\), không phù hợp với cách xây dựng ma trận \(A\).

Ngoài công thức, nên định nghĩa ngay:

> where \(j=\sqrt{-1}\) denotes the imaginary unit.

Hiện ký hiệu (j) xuất hiện từ Công thức (1) nhưng chưa được giải thích.

<span style="color: red; font-size: 1em; font-weight: bold;">Cách sửa của AI cho ý này đúng</span>
---


## 2. Phần dẫn đến Công thức (6): sai tham chiếu và thiếu giả thiết

Công thức:

\[
R_{xx}=ASA^H+R_n
\tag{6}
\]

là đúng nếu tín hiệu nguồn và nhiễu không tương quan.

Tuy nhiên, bản thảo hiện viết:

> Based on (1), the covariance matrix \(R_{xx}\) can also be expressed as...

Chính xác hơn phải dựa trên dạng vector ở **Công thức (2)**, không phải Công thức (1).

### Cách sửa phần văn bản

> Based on Eq. (2), and assuming that the source signals and the additive noise are uncorrelated, the covariance matrix can be expressed as
>
\[
 R_{xx}=ASA^H+R_n.
 \]

Không cần thay đổi chính Công thức (6), chỉ cần sửa câu dẫn và thêm giả thiết không tương quan:

\[
E[s(t)n^H(t)]=0.
\]

<span style="color: red; font-size: 1em; font-weight: bold;">Cách sửa của AI cho ý này đúng</span>
---

## 3. Công thức (9): phải thống nhất ký hiệu và điều kiện của nhiễu

### Dạng hiện tại

\[
R_{xx}=ASA^H+\sigma_{\text{noise}}^2I.
\tag{9}
\]

Nhưng phần giải thích bên dưới lại gọi công suất nhiễu là \(\sigma_n^2\). Hai ký hiệu này không thống nhất.

Ngoài ra, câu hiện tại nói:

> Since the noise is assumed to be Gaussian...

Chỉ giả sử nhiễu Gaussian thì **chưa đủ** để suy ra:

\[
R_n=\sigma_n^2I.
\]

Nhiễu còn phải là nhiễu trắng theo không gian, nghĩa là nhiễu tại các phần tử anten khác nhau không tương quan và có cùng phương sai.

### Cách sửa

\[
R_{xx}=ASA^H+\sigma_n^2I_M,
\tag{9}
\]

và sửa câu dẫn thành:

> Assuming zero-mean spatially white Gaussian noise with variance (\sigma_n^2), the noise covariance matrix is (R_n=\sigma_n^2I_M). Therefore, Eq. (6) becomes...

Trong đó:

\[
I_M\in\mathbb R^{M\times M}
\]

là ma trận đơn vị kích thước \(M\times M\).

Đây chủ yếu là lỗi giả thiết và ký hiệu, không phải sai cấu trúc toán học của Công thức (9).

<span style="color: red; font-size: 1em; font-weight: bold;">Cách sửa của AI cho ý này đúng</span>
---

## 4. Công thức (16): dùng sai đối tượng (x(t)) và không khớp kích thước

Trước đó, Công thức (2) đã định nghĩa:

\[
x(t)\in\mathbb C^{M\times1},
\]

tức là vector tín hiệu tại **một snapshot**.

Nhưng tại Công thức (16) <span style="color: red; font-size: 1em; font-weight: bold;"> cụ thể là ở phía bên trên 1 chút </span>, bản thảo lại viết \(x(t)\in\mathbb C^{M\times T}\). Như vậy, cùng một ký hiệu \(x(t)\) đang mang hai kích thước khác nhau.

### Cách sửa

Trước hết, định nghĩa ma trận chứa (T) snapshot:

\[
X_c=
\left[
x(1),x(2),\ldots,x(T)
\right]
\in\mathbb C^{M\times T}.
\]

Nếu tính cả chiều batch:

\[
X_c\in\mathbb C^{B\times M\times T}.
\]

Sau đó viết Công thức (16):

\[
X=
\operatorname{Stack}
\left(
\operatorname{Re}(X_c),
\operatorname{Im}(X_c)
\right)
\in\mathbb R^{B\times2\times M\times T}.
\tag{16}
\]

Trong đó, `Stack` có nghĩa là xếp phần thực và phần ảo thành hai kênh riêng biệt.

Nếu muốn giữ ký hiệu nối \(\parallel\), có thể viết:

\[
X=
\left[
\operatorname{Re}(X_c)
\parallel
\operatorname{Im}(X_c)
\right]
\in\mathbb R^{B\times2\times M\times T},
\]

nhưng phải nói rõ phép nối được thực hiện theo chiều kênh.
Đọc bản dịch là tự sửa được cái này kiểu chỉ cần thay cái \(x(t)\) thành \(X_c\) là xong cái phần "nhưng phải nói rõ phép nối được thực hiện theo chiều kênh." có thể không cần viết người ta vẫn hiểu được

![alt text](image-1.png)

![alt text](image.png)


---

## 5. Công thức (17): lặp lại đúng lỗi dấu phẩy của Công thức (14)

Trong phần mô tả Mamba Encoder, Công thức (17) vẫn đang viết:

\[
h'(t)=\overline Ah(t-1)+\overline Bx(t).
\]

Đây là lỗi giống Công thức (14) mà bạn vừa sửa.

### Cách sửa tối thiểu

\[
\begin{cases}
h(t)=\overline Ah(t-1)+\overline Bx(t),\\
y(t)=Ch(t).
\end{cases}
\tag{17}
\]

Hoặc dùng ký hiệu rời rạc chặt chẽ hơn:

\[
\begin{cases}
h_t=\overline Ah_{t-1}+\overline Bx_t,\
y_t=Ch_t.
\end{cases}
\tag{17}
\]

Tôi đề xuất sửa Công thức (17) giống hệt cách bạn đã sửa Công thức (14), để hạn chế thay đổi.

<span style="color: red; font-size: 1em; font-weight: bold;">Chưa thể thực hiện sửa phải xem nó có gì khác so với công thức số 14</span>

#### Kết luận chính xác

Trong **bản chưa sửa**, Công thức (14) và Công thức (17) **giống hệt nhau về mặt toán học và ký hiệu**:

\[
\begin{cases}
h'(t)=\overline A h(t-1)+\overline Bx(t),\\
y(t)=Ch(t).
\end{cases}
\]

Công thức (14) xuất hiện ở Mục 2.2 khi trình bày dạng SSM rời rạc tổng quát; Công thức (17) xuất hiện lại ở Mục 2.3 khi mô tả khối Mamba Encoder trong mô hình CNN–Mamba.  

Vì vậy, đúng như bạn nghi ngờ: **đây là sự lặp lại công thức**, không phải hai công thức khác nhau.

#### So sánh cụ thể

| Thành phần                              | Công thức (14)                            | Công thức (17)           | Kết luận                           |
| --------------------------------------- | ----------------------------------------- | ------------------------ | ---------------------------------- |
| Phương trình trạng thái                 | \(h'(t)=\overline Ah(t-1)+\overline Bx(t)\) | Giống hệt                | Trùng                              |
| Phương trình đầu ra                     | \(y(t)=Ch(t)\)                              | Giống hệt                | Trùng                              |
| Các ký hiệu (\overline A,\overline B,C) | Giống nhau                                | Giống nhau               | Trùng                              |
| Chỉ số thời gian                        | \(t,t-1\)                                   | \(t,t-1\)                  | Trùng                              |
| Ý nghĩa toán học được viết ra           | SSM rời rạc                               | SSM rời rạc              | Không có khác biệt trong công thức |
| Vị trí trong bài                        | Phần lý thuyết Mamba                      | Phần kiến trúc CNN–Mamba | Chỉ khác bối cảnh trình bày        |

#### Chúng có khác nhau về mục đích trình bày không?

Có, nhưng **chỉ khác về mục đích văn bản**, không khác về nội dung toán học.

##### Công thức (14)

Được đặt sau khi định nghĩa:

\[
\overline A=\exp(\Delta A),\qquad
\overline B=(\Delta A)^{-1}
\left(\exp(\Delta A)-I\right)\Delta B.
\]

Vì vậy, Công thức (14) có nhiệm vụ kết thúc phần suy dẫn từ SSM liên tục sang SSM rời rạc.

##### Công thức (17)

Được đưa vào khi mô tả các bước xử lý thực tế của Mamba Encoder. Ý định của tác giả nhiều khả năng là nhắc lại phương trình SSM đang được dùng trong khối Mamba.

Tuy nhiên, bài không bổ sung thêm:

* Ký hiệu mới;
* Điều kiện mới;
* Kích thước tensor;
* Tham số phụ thuộc đầu vào;
* Hay một biến đổi dành riêng cho kiến trúc đề xuất.

Do đó, Công thức (17) hiện chỉ là **bản sao của Công thức (14)**.

#### Vấn đề phát sinh sau khi bạn đã sửa Công thức (14)

Bạn đã sửa Công thức (14) thành:

\[
h(t)=\overline Ah(t-1)+\overline Bx(t).
\]

Nếu Công thức (17) vẫn giữ nguyên \(h'(t)\), bài sẽ xuất hiện tình trạng:

\[
\text{Eq. (14): }h(t)=\cdots
\]

nhưng:

\[
\text{Eq. (17): }h'(t)=\cdots
\]

Khi đó, hai công thức vốn định diễn đạt cùng một phương trình lại trở nên không nhất quán. Vì vậy, ít nhất bạn phải sửa Công thức (17) giống Công thức (14).

#### Phương án sửa tối ưu và ít thay đổi nhất

Tôi đề xuất **không xóa Công thức (17)** ở thời điểm này, vì xóa nó sẽ khiến các Công thức (18)–(22) phải đánh số lại. Đặc biệt, phản biện đã trực tiếp nhắc đến các Công thức (20) và (21), nên thay đổi số công thức có thể gây khó đối chiếu.

Hãy sửa Công thức (17) thành:

\[
\begin{cases}
h(t)=\overline Ah(t-1)+\overline Bx(t),\
y(t)=Ch(t).
\end{cases}
\tag{17}
\]

Đồng thời thay câu dẫn trước Công thức (17) bằng:

> **For completeness, the discrete-time SSM recurrence introduced in Eq. (14) is restated below in the context of the Mamba encoder:**

Bản dịch:

> **Để thuận tiện cho việc theo dõi, phương trình truy hồi SSM rời rạc đã được giới thiệu trong Công thức (14) được trình bày lại dưới đây trong bối cảnh của bộ mã hóa Mamba:**

Câu này nói rõ với phản biện rằng sự lặp lại là có chủ đích, không phải tác giả vô tình định nghĩa hai phương trình khác nhau.

#### Phương án học thuật gọn hơn

Về mặt viết bài khoa học, cách gọn hơn là không lặp lại công thức mà viết:

> **Each Mamba layer applies a causal depthwise convolution followed by the discrete-time SSM recurrence defined in Eq. (14).**

Bản dịch:

> Mỗi lớp Mamba áp dụng một phép tích chập nhân quả theo chiều sâu, sau đó thực hiện phương trình truy hồi SSM rời rạc đã được định nghĩa trong Công thức (14).

Tuy nhiên, cách này buộc phải xóa Công thức (17) và đánh lại toàn bộ công thức sau đó. Trong vòng phản biện hiện tại, tôi không đánh giá đây là phương án thuận tiện nhất.

##### Có thể biến Công thức (17) thành một công thức thực sự khác không?

Có thể, nếu tác giả muốn Công thức (17) mô tả rõ **selective SSM của Mamba**, thay vì chỉ lặp lại SSM thông thường. Ví dụ:

\[
\begin{cases}
h_t=\overline A_t h_{t-1}+\overline B_t x_t,\\
y_t=C_t h_t.
\end{cases}
\tag{17}
\]

Các chỉ số (t) trên \(\overline A_t,\overline B_t,C_t\) cho thấy một số tham số có thể thay đổi theo đầu vào hoặc theo từng bước chuỗi.

#### Chưa xác định

Chưa xác định code của nhóm đang biểu diễn trực tiếp \(\overline A_t,\overline B_t,C_t\) theo cách này hay đang dùng thư viện Mamba đóng gói sẵn. Vì vậy, không nên tự ý đổi Công thức (17) sang dạng tham số phụ thuộc (t) nếu chưa đối chiếu với code.

#### Chốt lại

* Trong bản chưa sửa, **Công thức (14) và (17) trùng nhau hoàn toàn**.
* Chúng chỉ khác vị trí và vai trò trình bày.
* Việc lặp lại không làm sai toán học, nhưng có tính dư thừa.
* Vì bạn đã sửa Công thức (14), cần sửa (h'(t)) thành (h(t)) trong Công thức (17) để tránh bất nhất.
* Phương án an toàn nhất hiện tại là giữ Công thức (17), sửa giống Công thức (14) và thêm câu nói rõ đây là phương trình được nhắc lại trong bối cảnh Mamba Encoder.



---

## 6. Công thức (18): không nhất quán giữa dữ liệu thực–ảo và hiệp phương sai Hermitian

Đây là một trong những điểm quan trọng nhất cần kiểm tra.

Bản thảo định nghĩa:

\[
\widehat X\in\mathbb R^{B\times2\times M\times T},
\]

tức là phần thực và phần ảo đã được tách thành hai kênh. Sau đó lại viết:

\[
\widehat R
=

\frac1T\widehat X\widehat X^H
\in\mathbb R^{B\times2\times M\times M}.
\tag{18}
\]

Vấn đề là phép chuyển vị Hermitian (H) được định nghĩa cho dữ liệu phức, trong khi \(\widehat X\) ở đây được tuyên bố là tensor thực có hai kênh. Công thức cũng chưa nói phép nhân được thực hiện trên những chiều nào.

### Cách sửa nếu code tái tạo tín hiệu phức

<span style="color: red;">

Trước tiên tái tạo tín hiệu phức:

\[
\widetilde X
=

\widehat X_{\mathrm{Re}}
+j\widehat X_{\mathrm{Im}}
\in\mathbb C^{B\times M\times T}.
\]

Sau đó tính ma trận hiệp phương sai:

\[
\widehat R
=

\frac1T
\widetilde X\widetilde X^H
\in\mathbb C^{B\times M\times M}.
\tag{18a}
\]

</span>

Cuối cùng tách phần thực và phần ảo để đưa vào CNN:

\[
R_{\mathrm{CNN}}
=

\operatorname{Stack}
\left(
\operatorname{Re}(\widehat R),
\operatorname{Im}(\widehat R)
\right)
\in\mathbb R^{B\times2\times M\times M}.
\tag{18b}
\]

#### Chưa xác định

Tôi chưa có code thực tế nên chưa xác định mô hình đang:

* Tái tạo tín hiệu phức rồi tính \(\widetilde X\widetilde X^H\); hay
* Tính hai ma trận tương quan riêng cho phần thực và phần ảo.

Hai cách này không tương đương. Vì vậy, **Công thức (18) chắc chắn cần kiểm tra**, nhưng dạng sửa cuối cùng phải khớp với code.

Đây là điểm bạn cần chuyển cho người phụ trách code xác nhận.

<span style="color: red; font-size: 1em; font-weight: bold;">Vấn đề AI đề cập là đúng cách giải quyết thì phần chỉ nên theo phần bôi đỏ chỗ cách chỉnh sửa (chỉ tuân theo công thức thôi còn mấy cái đằng sau không chính xác lắm)</span>

---

## 7. Công thức (19): ký hiệu nhãn đầu ra chưa đúng

### Dạng hiện tại

\[
[y(\theta_1,\ldots,\theta_k)]
=

\begin{cases}
1,&i=\theta_k,\\
0,&\text{otherwise}.
\end{cases}
\tag{19}
\]

Các vấn đề:

* Vế trái không có chỉ số \(i\).
* \(i\) là chỉ số phần tử vector nhưng lại được so sánh trực tiếp với một góc \(\theta_k\).
* Không thể hiện rõ trường hợp có \(K\) nguồn.
* Ký hiệu \(k\) ở \(\theta_k\) không được lượng hóa trong điều kiện.

### Cách sửa

Gọi \(\phi_i\) là góc thứ \(i\) trên lưới đầu ra và:

\[
\Theta={\theta_1,\theta_2,\ldots,\theta_K}
\]

là tập các góc thật. Khi đó:

\[
y_i=
\begin{cases}
1,&\phi_i\in\Theta,\\
0,&\phi_i\notin\Theta,
\end{cases}
\qquad i=1,2,\ldots,L.
\tag{19}
\]

Có thể định nghĩa thêm:

\[
\phi_i=\theta_{\min}+(i-1)\Delta\theta.
\]

Trong bài này:

\[
\Delta\theta=1^\circ,\qquad L=181.
\]

Công thức mới tự động áp dụng cho hai nguồn hoặc nhiều hơn hai nguồn.

<span style="color: red; font-size: 1em; font-weight: bold;">Cách sửa của AI cho ý này đúng</span>

---

## 8. Công thức (20): công thức Accuracy không khớp với phần mô tả

Bản thảo mô tả Accuracy là:

> Tỷ lệ mẫu mà mô hình dự đoán đúng toàn bộ các góc tới.

Nhưng công thức hiện tại lại cộng số lần từng góc dự đoán trùng góc thật từ \(-90^\circ\) đến \(90^\circ\), sau đó chia cho tổng số mẫu. Cách này có thể đếm nhiều lần trên cùng một mẫu và không biểu diễn đúng “toàn bộ các góc đều đúng”.

### Cách sửa

Gọi:

* \(N_{\mathrm{test}}\): số mẫu kiểm thử;
* \(\Theta_n\): tập góc thật của mẫu thứ (n);
* \(\widehat\Theta_n\): tập góc dự đoán của mẫu thứ (n);
* \(\mathbb I(\cdot)\): hàm chỉ thị, bằng 1 nếu điều kiện đúng và bằng 0 nếu sai.

Khi đó:

\[
\mathrm{Accuracy}
=

\frac{1}{N_{\mathrm{test}}}
\sum_{n=1}^{N_{\mathrm{test}}}
\mathbb I
\left(
\widehat\Theta_n=\Theta_n
\right).
\tag{20}
\]

Công thức này đúng với định nghĩa trong bài và không phụ thuộc vào việc có hai hay nhiều nguồn.

#### Chưa xác định

Chưa xác định code coi một góc là đúng khi:

* Bằng chính xác góc thật; hay
* Sai lệch trong một ngưỡng, chẳng hạn \(\pm1^\circ\).

Nếu code sử dụng ngưỡng sai số, điều kiện trong hàm chỉ thị phải được sửa tương ứng.

---

## 9. Công thức (21): mẫu số, cận tổng và ký hiệu đều không nhất quán

Công thức hiện tại có dạng gần như:

\[
\mathrm{RMSE}
=

\sqrt{
\frac1M
\sum_{i=1}^{M_{\mathrm{total}}}
(\widehat\theta_i-\theta_i)^2
}.
\]

Các vấn đề:

* \(M\) đã được dùng để chỉ số lượng anten.
* \(M_{\mathrm{total}}\) chưa được định nghĩa.
* Không có chỉ số mẫu kiểm thử.
* Không giải quyết trường hợp thứ tự các nguồn bị hoán đổi.
* Chưa thể hiện cách mở rộng lên \(K>2\).

### Cách sửa cho (K) nguồn

\[
\mathrm{RMSE}
=

\sqrt{
\frac{1}{N_{\mathrm{test}}K}
\sum_{n=1}^{N_{\mathrm{test}}}
\min_{\pi\in\mathcal S_K}
\sum_{k=1}^{K}
\left(
\widehat\theta_{n,\pi(k)}
-\theta_{n,k}
\right)^2
}.
\tag{21}
\]

Trong đó:

* \(\mathcal S_K\) là tập tất cả các hoán vị của \(K\) nguồn;
* \(\pi\) ghép các góc dự đoán với các góc thật sao cho tổng sai số nhỏ nhất.

Ví dụ, góc thật là:

\[
{-20^\circ,5^\circ,30^\circ}
\]

và dự đoán là:

\[
{30.1^\circ,-19.9^\circ,5.2^\circ},
\]

thì công thức vẫn ghép đúng các cặp góc, không phụ thuộc thứ tự đầu ra.

#### Chưa xác định

Công thức trên giả sử mô hình luôn trả về đúng \(K\) góc. Tuy nhiên, bản thảo nói dùng sigmoid và threshold, nên mô hình có thể trả về nhiều hơn hoặc ít hơn \(K\) góc.

Chưa xác định code đang:

* Lấy đúng \(K\) góc có xác suất cao nhất;
* Dùng threshold cố định;
* Hay loại bỏ các đỉnh gần nhau.

Quy tắc này phải được xác nhận trước khi chốt Công thức (21).

---

## 10. Công thức (22): trọng số đang nằm sai vị trí

### Dạng hiện tại

\[
\mathcal L(y_i,\widehat y_i)
=

-\omega_i
\sum_{i=1}^{L}
\left[
y_i\log\widehat y_i
+
(1-y_i)\log(1-\widehat y_i)
\right].
\tag{22}
\]

Vấn đề:

* \(i\) vừa xuất hiện ở vế trái, vừa là biến chạy trong tổng.
* \(\omega_i\) phụ thuộc vào \(i\) nhưng lại nằm ngoài dấu tổng.
* Vế trái nên là mất mát của cả vector, không phải riêng cặp \((y_i,\widehat y_i)\).
* Bài nói sử dụng `BCEWithLogitsLoss`, nhưng công thức lại được viết trực tiếp theo xác suất.

### Nếu dùng trọng số chung theo từng lớp

\[
\mathcal L(\mathbf y,\widehat{\mathbf y})
=
-\frac1L
\sum_{i=1}^{L}
\omega_i
\left[
y_i\log\widehat y_i
+
(1-y_i)\log(1-\widehat y_i)
\right].
\tag{22}
\]

### Nếu code dùng `pos_weight` của `BCEWithLogitsLoss`

\[
\mathcal L(\mathbf y,\mathbf z)
=

-\frac1L
\sum_{i=1}^{L}
\left[
p_i y_i\log\sigma(z_i)
+
(1-y_i)\log\left(1-\sigma(z_i)\right)
\right].
\tag{22}
\]

Trong đó:

* \(z_i\): logit đầu ra;
* \(\sigma(\cdot)\): hàm sigmoid;
* \(p_i\): trọng số dành cho lớp dương.

#### Chưa xác định

Chưa xác định code đang dùng đối số:

* `weight`; hay
* `pos_weight`; hay
* Một trọng số được tự tính bên ngoài.

Do đó, Công thức (22) chắc chắn phải sửa về mặt chỉ số, nhưng dạng trọng số cuối cùng phải đối chiếu với code.

---

## Những công thức có thể giữ nguyên

Nếu A.1 và Công thức (14) đã được sửa đúng như bạn nói, các công thức sau không có lỗi toán học rõ ràng buộc phải viết lại:

\[
(1),\ (2),\ (4),\ (5),\ (7),\ (8),\ (10),\ (13),\ (15).
\]

Tuy nhiên:

* Ở Công thức (10), nên nói rõ \(A,B,C\) lần lượt là ma trận trạng thái, ma trận đầu vào và ma trận đầu ra; không nên gọi chung là “state transition coefficients”.
* Ký hiệu \(A\) trong SSM trùng với ma trận lái \(A\) ở phần mô hình tín hiệu. Đây chưa phải lỗi đại số, nhưng dễ gây nhầm. Có thể đổi thành \(A_{\mathrm{SSM}},B_{\mathrm{SSM}},C_{\mathrm{SSM}}\).
* Công thức (15) là biểu diễn tích chập của SSM tuyến tính bất biến theo thời gian. Với Mamba có các tham số phụ thuộc đầu vào, nên thêm một câu rằng Mamba thực hiện phép tính bằng **selective scan**, thay vì một kernel tích chập cố định. Công thức có thể giữ lại nếu được giới hạn đúng phạm vi áp dụng.

### Thứ tự nên sửa

Ưu tiên theo mức độ chắc chắn:

1. **(17)** — bỏ dấu phẩy giống Công thức (14).
2. **(3)** — thêm chuyển vị (T).
3. **(19)** — sửa định nghĩa nhãn.
4. **(20)** — sửa Accuracy.
5. **(21)** — sửa RMSE.
6. **(16)** — thống nhất (x(t)) và ma trận nhiều snapshot.
7. **(18)** — đối chiếu code trước khi chốt.
8. **(22)** — đối chiếu cách dùng trọng số trong code.

Phản biện A.2 yêu cầu kiểm tra toàn bộ công thức và định nghĩa mọi ký hiệu ngay lần đầu xuất hiện, nên các lỗi trên không chỉ là cải thiện văn phong mà liên quan trực tiếp đến yêu cầu bắt buộc của phản biện. 

### Phần đọc thêm

Để tránh sửa sai nội dung thực nghiệm, hai công thức cần hỏi người phụ trách code trước tiên là **(18)** và **(22)**. Công thức (21) cũng cần xác nhận code chọn góc theo `top-K` hay theo ngưỡng sigmoid. Đây là ba vị trí mà bản thảo hiện chưa cung cấp đủ bằng chứng để tôi kết luận chính xác cách triển khai.


