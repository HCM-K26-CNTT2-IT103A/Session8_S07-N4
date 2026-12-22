# Trả lời & Bảng kiểm — Nha khoa Răng Xinh (N4)

## 1. Trả lời câu hỏi lý thuyết

### Câu 1: Khi chưa đặt thứ tự lớp (`z-index`) cho `.overlay`, chuột phải vào tên phòng khám ở đầu trang rồi chọn **Kiểm tra**, phần tử được chọn là gì và vì sao?
Phần tử được chọn là **tên phòng khám (hoặc phần tử bên trong phần đầu trang dính — `header`)**, không phải `.overlay`.

**Vì sao:**
- Phần đầu trang dính (`position: sticky` hoặc `position: fixed`) có thể nằm ở stacking context cao hơn hoặc xuất hiện sau trong luồng/chồng lớp nếu `.overlay` chưa có `z-index` đủ lớn để đè lên.
- Khi chưa đặt `z-index` cho `.overlay` (ở mức phủ lên toàn bộ header dính), phần đầu trang vẫn nằm ở lớp trên tại vị trí đó nên nhận sự kiện chuột/hit-test thay vì lớp phủ.

### Câu 2: Điểm tựa của nút "Đóng" (`.close-link`) là gì nếu bỏ `position` của `.dialog`?
Nếu bỏ `position: relative` (hoặc `position` định vị) của `.dialog`, nút `.close-link` (`position: absolute`) sẽ không còn khối chứa định vị gần nhất là `.dialog` nữa. Thay vào đó, điểm tựa của nó sẽ là **khối chứa định vị tổ tiên gần nhất có `position` khác `static`**, và nếu không có phần tử trung gian nào thì sẽ neo theo **khối chứa ban đầu (initial containing block / khung nhìn `<html>` / tài liệu)**.

---

## 2. Bảng kiểm ở chế độ thiết bị `390 x 844 px` trên `thong-bao.html`

| Kiểm | Kết quả mong đợi | Trạng thái / Ghi chú đối chiếu |
| --- | --- | --- |
| Lớp phủ, ở đầu trang và khi cuộn 300 px | Phủ từ `(0, 0)` tới `(390, 844)`; che cả phần đầu trang | Đạt (`position: fixed; inset: 0; z-index: 50;`) |
| Hộp `.dialog` | Rộng `351 px` tính đến viền, cách mép trái và mép phải `19.5 px`, cách mép trên `64 px` | Đạt (`90%` của `390 px` = `351 px`; `(390 - 351) / 2 = 19.5 px`; `4rem = 64 px`) |
| Nút "Đóng" | Cách viền trên, viền phải của hộp `12 px` | Đạt (`0.75rem = 12 px` ở cỡ chữ mặc định `16 px`) |
| Cùng trang, đổi Cỡ chữ của Chrome sang Lớn rồi tải lại (vẫn `390 x 844 px`) | Nút "Đóng" vẫn nhìn thấy trọn trong khung nhìn; chuột phải vào nút, chọn Kiểm tra: phần tử là liên kết "Đóng". Nhớ trả Cỡ chữ về Trung bình | Đạt (.close-link dùng position: absolute; top: 0.75rem; right: 0.75rem; neo theo .dialog có position: relative, không phụ thuộc font-size gốc nên vẫn nằm ở góc trên phải)|
| `index.html` | Không có hộp, phần đầu trang vẫn dính khi cuộn | Đạt (dùng chung `css/style.css`, không sửa HTML, không đổi quy tắc `header` có sẵn) |
