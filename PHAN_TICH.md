Phân tích và thiết kế: danh sách chờ nâng hạng Vietnam Airlines
1. Input / Output
- Chức năng: Xem danh sách ưu tiên
Dữ liệu nhập (kiểu): List hành khách
Kết quả in ra khi hợp lệ: Danh sách xếp theo hạng, điểm giảm dần, giờ tăng dần, mã tăng dần
Thông báo trong các bẫy: Danh sách chờ đang trống, không sửa list gốc

- Chức năng: Thêm hành khách chờ
Dữ liệu nhập (kiểu): Mã, tên, hạng, điểm, giờ (str, str, str, int, str)
Kết quả in ra khi hợp lệ: Đã thêm VNxxxx
Thông báo trong các bẫy: Sai mã, trùng mã, tên trống, sai hạng, điểm hoặc giờ

- Chức năng: Cấp ghế Thương gia
Dữ liệu nhập (kiểu): Số ghế k (int)
Kết quả in ra khi hợp lệ: Cấp cho k người ưu tiên nhất, in số người còn chờ
Thông báo trong các bẫy: Số ghế phải từ 1 đến n, Danh sách chờ đang trống

- Chức năng: Thoát
Dữ liệu nhập (kiểu): Lựa chọn 4 (str)
Kết quả in ra khi hợp lệ: Kết thúc chương trình
Thông báo trong các bẫy: Chọn menu sai thì báo lỗi và nhập lại

2. Luồng chương trình
- Tạo danh sách 7 hành khách mẫu
- Hiển thị menu 4 chức năng
- Chọn 1: Dùng sorted() với khóa tuple
- Chọn 2: Kiểm tra dữ liệu đúng thứ tự rồi thêm
- Chọn 3: Kiểm tra k, cấp ghế và xóa người được cấp
- Chọn 4: Thoát, chọn sai báo lỗi

3. Khóa tuple, chạy tay
- Khóa: (TIER_RANK[hạng], -điểm, giờ, mã)
- Python so từ trái sang phải, bằng nhau mới xét phần tiếp theo
    VN1001: (3, -52000, 06:40, VN1001)
    VN1002: (1, -88000, 06:55, VN1002)
    VN1003: (0, -150000, 07:20, VN1003)
    VN1004: (1, -88000, 06:30, VN1004)
    VN1005: (2, -61000, 06:10, VN1005)
    VN1006: (4, 0, 06:05, VN1006)
    VN1007: (1, -120000, 07:05, VN1007)
- Thứ tự: VN1003 -> VN1007 -> VN1004 -> VN1002 -> VN1005 -> VN1001 -> VN1006

4. Hai cách làm sai và kết quả sai
- So hạng bằng chuỗi: Bạc đứng trước Bạch kim, Thường trước Vàng, sai thứ tự ưu tiên
- Dùng reverse=True với khóa (hạng, điểm, giờ): Hạng bị xếp sai và giờ check-in muộn lại đứng trước giờ sớm. Ví dụ VN1002 đứng trước VN1004 dù check-in muộn hơn

5. Big-O
- priority_list: O(n log n) thời gian, O(n) bộ nhớ
- upgrade: O(n log n) thời gian, O(n) bộ nhớ
- TIER_RANK: O(1) trung bình vì tra cứu dict bằng khóa
- Với 30.000 hành khách, sorted() vẫn đáp ứng tốt yêu cầu hiệu năng
