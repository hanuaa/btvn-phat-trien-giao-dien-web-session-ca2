# P3. Ba bản trang lịch chiếu của câu lạc bộ Rạp Nhỏ Tầng Hai

## 1 và 2. Dự đoán và đo

| Bản | Dự đoán số vùng | Vùng đo được | Trình kiểm: lỗi, cảnh báo | Hình ở 390 px so với bản B |
|---|---|---|---|---|
| A | 0, vì toàn `div` | 0 vùng | 0 lỗi, 0 cảnh báo | Giống với bản B |
| B | 5 vùng header, main, aside, footer,nav| banner, main, complementary, contentinfo,navigation | 0 lỗi, 0 cảnh báo | Gốc để so |
| C | 3 vùng header, main, nav | banner, main, navigation| 0 lỗi, 0 cảnh báo | giống vơi bản B 


1. Vì sao bản C ít vùng hơn bản B dù dùng cùng các thẻ
-  Vì  cùng bộ thẻ ở bản C cách sắp xếp và lồng ghép thẻ khác bản B ví dụ thẻ bị đặt lồng vào vùng khác thay vì đứng ở cấp tạo vùng độc lập khiến trình duyệt dựng cây trợ năng không tách riêng chúng thành các vùng điều hướng riêng lẻ nên số vùng đo được ít hơn
 -Tại vì dù dùng cùng các thẻ ngữ nghĩa, cách lồng thẻ ở bản C đã làm thay đổi vai trò trong cây trợ năng thẻ aside bị đặt lồng bên tron article và khiến trình duyệt không coi nó là vùng bổ trợ độc lập ở cấp trang nữa nên mất vai trò complementary
- Thẻ footer bị đặt lồng bên trong main, khiến nó đóng vai trò chân nội dung bên trong vùng chính thay vì chân toàn trang nên mất vai trò contentinfo
2. Vì sao trình kiểm không giúp chọn
- Trình kiểm chỉ kiểm tra tính hợp lệ của cú pháp thẻ HTML vẫn có thể báo 0 lỗi 0 cảnh báo dù cấu trúc vùng khác nhau chứ không đánh giá trải nghiệm điều hướng của người dùng trình đọc màn hình hay giao diện thực tế ở khung
3. Em chọn bản B vì có cấu trúc vùng trợ năng rõ ràng và đầy đủ. Khi dùng trình đọc màn hình thì dễ dàng nhận biết và chuyển nhanh dữ các khu vực chính, khu vực phụ, chân trang 
