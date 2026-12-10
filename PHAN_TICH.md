# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ            | Thông báo trong các bẫy                      |
| --------- | ------------------- | ----------------------------------- | -------------------------------------------- |
| 1         | Không có            | In ra các hóa đơn                   | Chưa có hóa đơn nào                          |
| 2         | int                 | Đã thêm hóa đơn thành công          | Số tiền phải là số nguyên từ 1000 - 5000000  |
| 3         | int                 | Đếm và in số đơn thỏa mãn điều kiện | Ngưỡng phải là số nguyên dương               |
| 4         | Không               | Hiển thị hóa đơn lớn nhất           | Chưa có hóa đơn nào                          |
| Menu      | int                 | Hiển thị menu chức năng             | Lựa chọn không hợp lệ. Vui lòng chọn lại 1-5 |

## 2. Luồng chương trình

chức năng 1: duyệt qua danh sách hóa đơn, in từng hóa đơn với STT của hóa đơn

chức năng 2:

1. Nhập số tiền
2. Kiểm tra dữ liệu rồi thêm hóa đơn
3. Nếu hợp lệ: Hiển thị đã thêm hóa đơn thành công
4. Nếu nhập số tiền <1000 hiển thị thông báo số tiền phải là số nguyên từ 1000 - 5000000

chức năng 3:

1. nhập ngưỡng hóa đơn
2. Đếm số hóa đơn đạt yêu cầu
3. nếu hợp lệ: đếm và in số đơn thỏa mãn điều kiện
4. nếu không hợp lệ: ngưỡng phải là số nguyên dương

chức năng 4:

1. Hiển thị hóa đơn lớn nhất

chức năng 5:

1. Thoát chương trình hiện thị "Cảm ơn quý khách. Hẹn gặp lại!"

MENU: Hiển thị menu, chọn chức năng, chia ra tồn tại và không tồn tại

1. nếu có: thực hiện chức năng
2. nếu không: Lựa chọn không hợp lệ. Vui lòng chọn lại 1-5

## 3. Ba hàm đệ quy

| Hàm          | Trường hợp cơ sở                                                                               | Bước đệ quy                                                                                                                                      | Vì sao dừng                                                                                           |
| ------------ | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| total_points | Nếu danh sách rỗng thì trả về 0                                                                | Lấy số tiền hóa đơn đầu tiên // 10.000 + kết quả tính điểm của phần danh sách còn lại                                                            | Mỗi lần gọi hàm, danh sách giảm đi một phần tử<br />Khi danh sách rỗng thì hàm dừng                   |
| count_big    | Nếu danh sách rỗng thì trả về 0                                                                | Kiểm tra hóa đơn đầu tiên nếu số tiền lớn hơn hoặc bằng ngưỡng thì cộng 1, nếu không thì cộng 0<br /> Sau đó tiếp tục kiểm tra danh sách còn lại | Danh sách giảm dần sau mỗi lần gọi<br />Khi danh sách rỗng thì trả về 0 và kết thúc                   |
| largest      | Nếu danh sách rỗng thì trả về None<br />Nếu danh sách chỉ có một phần tử thì trả về phần tử đó | Tìm giá trị lớn nhất trong phần danh sách rồi so sánh với phần tử đầu tiên và trả về giá trị lớn hơn                                             | Mỗi lần gọi hàm số lượng phần tử trong danh sách sẽ giảm<br /> Khi còn một phần tử thì trả về kết quả |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):

total_points([45000, 120000, 59000])

    	|_____ 4 + total_points([120000, 59000])

    				|_____ 12 + total_points([59000])

                                      			|_____ 5 + total_points([])

                                                   				|_____ 0

Kết quả: 4 + 12 + 5 + 0 = 21 điểm

## 4. Hội viên có 5.000 hóa đơn

Chương trình sẽ gặp lỗi giới hạn độ sâu đệ quy (RecursionError)

Vì nếu một hội viên có 5.000 hóa đơn thì các hàm đệ quy phải gọi lại chính nó nhiều lần để xử lý hết danh sách, khi danh sách quá lớn, chương trình có thể không xử lý được do giới hạn của Python
