```markdown
# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | `sub_choice` (`str`: `"1"` theo bảng gốc, `"2"` xếp hạng giảm dần). | Các dòng `<stt>. <mã> \| <họ tên> \| <doanh số> triệu`. | - Bảng rỗng: `Chưa có nhân viên nào.`<br>- Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 2 (2 thao tác) | `sub_choice` (`str`: `"1"` cộng doanh số, `"2"` xóa nhân viên), `code` (`str`), `amount_text` (`str` số nguyên dương khi chọn `"1"`). | - Cộng doanh số: `Đã cộng doanh số cho <MÃ>. Doanh số hiện tại: <ds> triệu.`<br>- Xóa nhân viên: `Đã xóa nhân viên <MÃ> - <Họ tên>.` | - Menu phụ sai: `Lựa chọn không hợp lệ.`<br>- Không có mã: `Lỗi: Không có nhân viên <MÃ>`<br>- Doanh số sai (`0`, âm, thực, chữ, rỗng): `Lỗi: Doanh số phải là số nguyên dương` |
| 3 | Không có input bổ sung (đọc từ `staff`). | `Cao nhất: <thông tin NV>`<br>`Thấp nhất: <thông tin NV>` | - Bảng rỗng: `Chưa có nhân viên nào.`<br>- Doanh số bằng nhau: giữ người đứng trước. |
| 4 (2 thống kê) | `sub_choice` (`str`: `"1"` đếm KPI, `"2"` trung bình); nếu chọn `"1"` nhập `threshold_text` (`str` số nguyên dương). | - Đếm KPI: `Đạt KPI <ngưỡng> triệu: <đạt>/<tổng> nhân viên.`<br>- Trung bình: `Doanh số trung bình: <x,y> triệu` | - Menu phụ sai: `Lựa chọn không hợp lệ.`<br>- Ngưỡng KPI sai: `Lỗi: Ngưỡng KPI phải là số nguyên dương`<br>- Bảng rỗng khi tính trung bình: `Chưa có nhân viên nào.` (không chia cho `0`). |
| Menu chính, menu phụ | `choice` (`str`) ở menu chính (`"1"`..`"5"`); `sub_choice` (`str`) ở menu phụ. | Chạy chức năng tương ứng; chọn `"5"` in `Đã chốt bảng doanh số. Tạm biệt!` và thoát. | - Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`<br>- Menu phụ sai: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

```text
BẮT ĐẦU
  Khởi tạo danh sách staff = make_staff()
  LẶP VÔ HẠN:
    In menu chính (1..5), đọc choice = input(...).strip()
    NẾU choice == "1":
      In menu phụ xem (1: theo bảng, 2: xếp hạng), đọc sub_choice
      Nếu sub_choice không thuộc {"1", "2"} -> in "Lựa chọn không hợp lệ."
      Ngược lại nếu staff rỗng -> in "Chưa có nhân viên nào."
      Ngược lại:
        - Nếu "1": in danh sách staff có STT
        - Nếu "2": gọi ranking(staff) (trả list mới, không đổi staff) và in có STT
    NGƯỢC LẠI NẾU choice == "2":
      In menu phụ cập nhật (1: cộng doanh số, 2: xóa nhân viên), đọc sub_choice
      - Nếu "1": nhập mã và doanh số đơn mới -> gọi add_sales; báo "Lỗi: <msg>" nếu ValueError
      - Nếu "2": nhập mã -> gọi remove_staff; báo "Lỗi: <msg>" nếu ValueError
      - Khác: in "Lựa chọn không hợp lệ."
    NGƯỢC LẠI NẾU choice == "3":
      Nếu staff rỗng -> in "Chưa có nhân viên nào."
      Ngược lại -> gọi best_and_worst(staff) trong 1 lượt duyệt (không sắp xếp, không max/min)
      In hai dòng "Cao nhất: ..." và "Thấp nhất: ..."
    NGƯỢC LẠI NẾU choice == "4":
      In menu phụ thống kê (1: đạt KPI, 2: doanh số trung bình), đọc sub_choice
      - Nếu "1": nhập ngưỡng KPI -> gọi count_kpi; báo "Lỗi: <msg>" nếu ValueError
      - Nếu "2": gọi average_sales; nếu None in "Chưa có nhân viên nào.", ngược lại in định dạng 1 chữ số thập phân dùng dấu phẩy
      - Khác: in "Lựa chọn không hợp lệ."
    NGƯỢC LẠI NẾU choice == "5":
      In "Đã chốt bảng doanh số. Tạm biệt!"
      THOÁT VÒNG LẶP
    NGƯỢC LẠI:
      In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
KẾT THÚC