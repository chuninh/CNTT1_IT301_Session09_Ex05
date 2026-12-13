Phân tích lỗi: chồng phiếu xuất kho cài bằng chuỗi nút
1. Chuỗi nút sau ba lần push; head sau lần pop đầu
Sau khi push lần lượt PX01, PX02, PX03, chuỗi nút là:
head
 |
 v
[PX03 | next] -> [PX02 | next] -> [PX01 | None]
PX03 nằm trên cùng vì đây là phiếu được push cuối cùng.

Trong mã cũ, pop() chỉ thực hiện:
value = self.head.value
return value
Vì không cập nhật head, sau lần pop đầu tiên head vẫn trỏ đến nút PX03. Do đó lần pop tiếp theo vẫn đọc và trả về PX03. _size cũng không thay đổi nên màn hình luôn báo 3 phiếu.
2. Sửa pop; thứ tự các dòng
Cách sửa:
value = self.head.value
self.head = self.head.next
self._size -= 1
return value
Thứ tự đúng là:
1. Đọc và lưu giá trị của nút đầu.
2. Chuyển head sang nút kế tiếp.
3. Giảm _size đi 1.
4. Trả về giá trị đã lưu.
Nếu chuyển head trước khi đọc value, chương trình sẽ đọc giá trị của nút kế tiếp thay vì nút cần lấy. Nếu không lưu giá trị trước khi chuyển head, mã phiếu vừa lấy có thể bị mất khỏi tham chiếu của ngăn xếp.
3. Nút PX03 cũ sau khi sửa
Sau khi pop() lưu giá trị PX03 và chuyển head sang PX02, nút PX03 không còn được ngăn xếp tham chiếu đến.

Khi không còn tham chiếu nào khác đến nút đó, Python có thể thu hồi bộ nhớ của nút thông qua cơ chế quản lý bộ nhớ và garbage collection. Biến value chỉ giữ chuỗi mã phiếu PX03, không giữ nút Node.
4. Vì sao peek trả None là sai?
Đặc tả yêu cầu peek() trên chồng rỗng phải ném:
IndexError("ngăn xếp rỗng")
Nếu trả None, chương trình gọi peek() có thể hiểu nhầm None là một giá trị phiếu hợp lệ. Ví dụ, màn hình quầy hiển thị mã phiếu None hoặc chuyển None sang bước tra cứu phiếu, khiến nhân viên không phân biệt được chồng rỗng với dữ liệu phiếu bị thiếu.

Vì vậy, peek() phải kiểm tra head is None và ném đúng ngoại lệ.
5. Big-O; vì sao cần _size?
Phương thức	Độ phức tạp	Giải thích
push(slip)	O(1)	Tạo nút mới và nối vào đầu
pop()	O(1)	Lấy nút đầu, chuyển head
peek()	O(1)	Đọc giá trị tại head
size()	O(1)	Trả về _size


Cần duy trì _size để lấy số phiếu còn lại trong O(1). Nếu không lưu _size, mỗi lần gọi size() phải duyệt toàn bộ chuỗi nút để đếm, mất O(n).
6. Bộ dữ liệu thử
Dữ liệu	Kết quả mong đợi
Push một phiếu PX01, sau đó pop	Trả về PX01; chồng rỗng; size = 0
Pop trên chồng rỗng	"Ném IndexError(""ngăn xếp rỗng"")"
Push PX02 sau khi đã pop hết	Peek trả PX02; size = 1; pop trả PX02
Push PX01, gọi peek hai lần liên tiếp	Cả hai lần đều trả PX01; size vẫn = 1


7. So sánh SlipStack và ArrayStack
Giả sử ArrayStack dùng Python list và đặt đỉnh ở cuối danh sách.
Tiêu chí	SlipStack (danh sách liên kết)	                    ArrayStack (Python list)
Push	    O(1)	                                            O(1) trung bình/amortized
Pop	        O(1)	                                            O(1) trung bình
Peek	    O(1)	                                            O(1)
Size	    O(1) nếu có _size	                                O(1) với len()
Bộ nhớ thêm	Mỗi phiếu cần một đối tượng Node và con trỏ next	Mảng tham chiếu có thể còn dung lượng dự phòng;không cần đối tượng Node riêng
Mở rộng	    Không cần cấp phát lại toàn bộ chuỗi	            Có thể phải cấp phát mảng lớn hơn khi vượt sức chứa


Kết luận: SlipStack phù hợp với yêu cầu bài học về ngăn xếp bằng chuỗi nút. ArrayStack thường gọn hơn về cấu trúc và tận dụng được list có sẵn của Python, nhưng không đáp ứng yêu cầu bài này về việc cài đặt bằng linked list.