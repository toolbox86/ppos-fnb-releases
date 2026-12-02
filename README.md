# PPOS-FnB — Phần mềm bán hàng cho quán ăn uống


**Gọi món, tính tiền ngay trên máy của quán.** PPOS-FnB chạy trên máy quầy của quán: máy quầy làm máy chủ trong quán, điện thoại của nhân viên gọi món tại bàn và bán chung một kho qua mạng Wi-Fi nội bộ — mất mạng vẫn bán bình thường, dữ liệu luôn nằm trên máy của quán.


![Phiên bản](https://img.shields.io/badge/phiên_bản-v1.0.8-blue) ![Windows](https://img.shields.io/badge/Windows-10%2F11-blue) ![Gói Free](https://img.shields.io/badge/Free-miễn_phí_vĩnh_viễn-green)


## ⬇️ Tải về


- **Tải bản cài đặt mới nhất:** vào mục **[Releases](https://github.com/toolbox86/ppos-fnb-releases/releases)** của kho này và tải file `PPOS-FnB.exe`.
- **Trang giới thiệu & bảng giá:** [fnb.pposoffline.com](https://fnb.pposoffline.com)


## 🆕 Có gì mới trong bản v1.0.8


- **Thêm sản phẩm theo loại** — bấm "Thêm hàng mới" là chọn ngay Hàng đóng gói bán lại (Coca, bánh kẹo…) hoặc Món chế biến tại quán (trà sữa, mì cay…), kèm lối thêm Bán thành phẩm, Nguyên liệu, Dịch vụ. Máy tự xếp nhóm thuế, điền sẵn đơn vị và chỉ hiện những ô cần cho loại đó — chủ quán không phải nghĩ tới thuế.
- **Khai thực đơn nhanh hơn** — nút "Lưu & thêm tiếp" khi khai nhiều món cùng loại; đang khai định lượng mà thiếu nguyên liệu thì tạo mới ngay tại chỗ.
- **Nguyên liệu có loại riêng** — chỉ để nấu, không hiện ở màn bán hàng; danh sách sản phẩm lọc được theo loại món và có mục "Chưa có định lượng" để rà soát món chưa khai công thức. Form sản phẩm chia 4 nhóm gọn gàng, hiện luôn giá vốn món và % food cost.
- **Mẻ sản xuất có hạn dùng theo giờ** — mẻ sắp hết hạn được cảnh báo, mẻ hết hạn tự ngừng bán và xuất hủy được đúng mẻ đó.
- **Xuất hủy có duyệt PIN** — phiếu từ 200.000đ trở lên cần quản lý duyệt bằng PIN (mức tiền chỉnh được), hủy phiếu cần PIN ở cả hai màn phiếu kho, cả hai loại phiếu in được có chỗ ký tên.
- **Excel mang đủ dữ liệu FnB** — loại món, định lượng, topping, cỡ, thuế suất khi xuất/nhập; quán mới được gợi ý sẵn 8 nhóm hàng mẫu.
- **Cách lên 1.0.8:** máy đang dùng bản 1.0 trở lên sẽ thấy thông báo có phiên bản mới **ngay trong phần mềm** — bấm **Cập nhật ngay** là xong, không phải tải lại file cài đặt. Khách mới tải file `PPOS-FnB.exe` của bản này. **Dữ liệu bán hàng giữ nguyên tuyệt đối.**

Xem chi tiết: [Release v1.0.8](https://github.com/toolbox86/ppos-fnb-releases/releases/tag/v1.0.8)


## 🆕 Có gì mới trong bản v1.0.7


- **Phiếu sản xuất có giao diện mới** — danh sách theo ngày với mã phiếu, xem chi tiết trong hộp thoại, ghi rõ số lượng dự kiến và thực tế làm được, giá trị nguyên liệu của từng mẻ.
- **Hủy phiếu có dấu vết** — phiếu sản xuất làm sai hủy được để hoàn lại nguyên liệu vào kho, phiếu vẫn giữ trong danh sách với trạng thái Đã hủy, không xóa mất dấu vết.
- **Xuất hủy / hao hụt mạnh hơn hẳn** — một phiếu hủy được nhiều mặt hàng cùng lúc, chọn đúng lô hàng cần hủy, tổng giá trị hao hụt hiện rõ và có thống kê theo từng lý do (hết hạn, nấu thừa cuối ngày, hư hỏng...).
- **Báo cáo quán ăn** có thêm giá trị xuất hủy trong kỳ để đối chiếu chênh lệch kho.
- **Cách lên 1.0.7:** máy đang dùng bản 1.0 trở lên sẽ thấy thông báo có phiên bản mới **ngay trong phần mềm** — bấm **Cập nhật ngay** là xong, không phải tải lại file cài đặt. Khách mới tải file `PPOS-FnB.exe` của bản này. **Dữ liệu bán hàng giữ nguyên tuyệt đối.**

Xem chi tiết: [Release v1.0.7](https://github.com/toolbox86/ppos-fnb-releases/releases/tag/v1.0.7)


## 🆕 Có gì mới trong bản v1.0.6


- **Sửa lỗi đồng bộ cấu hình** — thay đổi ở màn Bàn & khu vực và các màn cài đặt nay được giữ lại chắc chắn khi nhiều thiết bị cùng làm việc, không còn bị mất khi một máy khác vừa bán hàng xong.
- **Thêm bàn hàng loạt rõ ràng hơn** — nhập sai số lượng sẽ báo để sửa ngay, không tạo bàn sai; tiền tố có sẵn số ở cuối (ví dụ "Bàn 9") sinh tên nối tiếp đúng thứ tự.
- **Thẻ bàn đang có khách ở màn thiết lập** có nền cam nhạt nổi bật, dễ nhìn như ở sơ đồ bán hàng.
- **Tăng cường ổn định** đồng bộ giữa máy quầy và điện thoại.
- **Cách lên 1.0.6:** máy đang dùng bản 1.0 trở lên sẽ thấy thông báo có phiên bản mới **ngay trong phần mềm** — bấm **Cập nhật ngay** là xong, không phải tải lại file cài đặt. Khách mới tải file `PPOS-FnB.exe` của bản này. **Dữ liệu bán hàng giữ nguyên tuyệt đối.**

Xem chi tiết: [Release v1.0.6](https://github.com/toolbox86/ppos-fnb-releases/releases/tag/v1.0.6)


## 🆕 Có gì mới trong bản v1.0.5


- **Bàn & khu vực làm mới** — bàn hiển thị bằng hình bàn theo đúng số chỗ ngồi: nhìn là biết bàn lớn bàn nhỏ, bàn trống hay đang có khách.
- **Chế độ trạng thái bàn (tự bật/tắt)** — bàn đang phục vụ hiện thêm thời gian khách đã ngồi và tiền tạm tính; quán đông bàn có thể tắt để xem thẻ bàn dạng gọn.
- **Tạo bàn nhanh khi mới cài đặt** — khai số lượng, tiền tố và số bắt đầu là phần mềm sinh đủ bàn cho cả khu vực.
- **Cho bàn "Ngừng hoạt động" tạm thời** — bàn hỏng hoặc khu vực đang sửa ẩn khỏi sơ đồ bán hàng thay vì phải xóa hẳn.
- **Sắp xếp lại thứ tự bàn** ngay trong màn thiết lập; **khung giờ phụ thu** nhập theo từng hàng rõ ràng, kèm dòng tóm tắt dễ kiểm tra.
- **Cách lên 1.0.5:** máy đang dùng bản 1.0 trở lên sẽ thấy thông báo có phiên bản mới **ngay trong phần mềm** — bấm **Cập nhật ngay** là xong, không phải tải lại file cài đặt. Khách mới tải file `PPOS-FnB.exe` của bản này. **Dữ liệu bán hàng giữ nguyên tuyệt đối.**

Xem chi tiết: [Release v1.0.5](https://github.com/toolbox86/ppos-fnb-releases/releases/tag/v1.0.5)


## 🆕 Có gì mới trong bản v1.0.4


- **Kho hóa đơn điện tử mới** — mục **Đơn hàng → Hóa đơn điện tử** gom mọi hóa đơn điện tử đã xuất về một chỗ: tra cứu theo số hóa đơn, lọc theo trạng thái, thấy rõ hóa đơn nào đã gửi email cho khách.
- **In hóa đơn điện tử ngay tại quầy** — nút **In HĐĐT** trong chi tiết đơn và trong Kho, in đúng bản PDF hóa đơn gốc.
- **Tải PDF từng hóa đơn** để gửi khách khi cần; **tải XML hàng loạt** một lần cho nhiều hóa đơn và **xuất Excel danh sách** để đối soát với kế toán.
- **Thiết lập tính thuế dễ chọn đúng ngành hơn** — thêm dòng chú thích giúp quán ăn, cà phê, trà sữa chọn đúng nhóm ngành nghề.
- **Cách lên 1.0.4:** máy đang dùng bản 1.0 trở lên sẽ thấy thông báo có phiên bản mới **ngay trong phần mềm** — bấm **Cập nhật ngay** là xong, không phải tải lại file cài đặt. Khách mới tải file `PPOS-FnB.exe` của bản này. **Dữ liệu bán hàng giữ nguyên tuyệt đối.**

Xem chi tiết: [Release v1.0.4](https://github.com/toolbox86/ppos-fnb-releases/releases/tag/v1.0.4)


## 🆕 Có gì mới trong bản v1.0.3


- **Xuất hóa đơn điện tử ngay trong phần mềm qua SePay** — đáp ứng cơ chế hóa đơn điện tử khởi tạo từ máy tính tiền theo Nghị định 70/2025. Bán xong là hóa đơn tự xuất, xem PDF và tải XML ngay trong chi tiết đơn, không cần mở thêm phần mềm hóa đơn riêng.
- **Thay thế & điều chỉnh hóa đơn ngay trong app** — hóa đơn xuất sai nội dung thì lập hóa đơn thay thế; hủy đơn đã xuất hóa đơn thì phần mềm tự lập hóa đơn điều chỉnh giảm toàn bộ để đối trừ doanh thu.
- **Hỗ trợ cả 2 mẫu hóa đơn** — hóa đơn bán hàng cho hộ kinh doanh và hóa đơn GTGT cho doanh nghiệp kê khai khấu trừ, thuế suất khai theo từng món.
- **Thiết lập một lần, cực dễ** — dán 2 mã kết nối SePay vào mục Cài đặt, phần mềm tự dò tài khoản, mẫu hóa đơn và số hóa đơn còn lại; mặc định tự xuất ngay sau mỗi lần thu tiền.
- **Quán gói Free được nhắc sớm** — khi doanh thu năm tiến gần ngưỡng bắt buộc dùng hóa đơn điện tử, mục Thuế hiện thẻ nhắc để quán chuẩn bị trước.
- **Cách lên 1.0.3:** máy đang dùng bản 1.0 trở lên sẽ thấy thông báo có phiên bản mới **ngay trong phần mềm** — bấm **Cập nhật ngay** là xong, không phải tải lại file cài đặt. Khách mới tải file `PPOS-FnB.exe` của bản này. **Dữ liệu bán hàng giữ nguyên tuyệt đối.**

Xem chi tiết: [Release v1.0.3](https://github.com/toolbox86/ppos-fnb-releases/releases/tag/v1.0.3)


## 🆕 Có gì mới trong bản v1.0.2


- **Báo cáo món hủy theo người và lý do** ngay trong Báo cáo quán ăn — biết món nào bị hủy, ai hủy, vì sao.
- **Đơn giao đi có thêm phí giao hàng**, in rõ trên hóa đơn.
- **Phiếu xuất hủy nguyên liệu** cho phần nấu thừa, hết hạn, hư hỏng — cuối kỳ đối chiếu được vào cột "Đã xuất hủy" trong báo cáo chênh lệch kho.
- **Khai định lượng nguyên liệu bằng bảng chọn–điền**, dễ hơn hẳn ô chữ trước đây.
- **Cách lên 1.0.2:** máy đang dùng bản 1.0 trở lên sẽ thấy thông báo có phiên bản mới **ngay trong phần mềm** — bấm **Cập nhật ngay** là xong. **Dữ liệu bán hàng giữ nguyên tuyệt đối.**

Xem chi tiết: [Release v1.0.2](https://github.com/toolbox86/ppos-fnb-releases/releases/tag/v1.0.2)


## 🆕 Có gì mới trong bản v1.0.1


- **Phân định rõ gói Free / Pro cho các tính năng quán ăn** — phụ thu theo khu vực, gộp/chuyển/tách bàn, in phiếu bếp và màn hình bếp KDS thuộc gói Pro; gói Free vẫn bán hàng, mở bàn và in tem dán ly đầy đủ.
- **Tem dán ly in thêm tên khách** ở cả 2 gói — ly ra đúng người, đỡ nhầm khi quán đông.
- **Cách lên 1.0.1:** máy đang dùng bản 1.0 sẽ thấy thông báo có phiên bản mới **ngay trong phần mềm** — bấm **Cập nhật ngay** là xong. **Dữ liệu bán hàng giữ nguyên tuyệt đối.**

Xem chi tiết: [Release v1.0.1](https://github.com/toolbox86/ppos-fnb-releases/releases/tag/v1.0.1)


## 🆕 Bản v1.0 — bản phát hành đầu tiên


- **Sơ đồ bàn & khu vực** — mở đơn tại bàn / mang về / giao đi, chuyển bàn, gộp bàn, tách đơn chia tiền, phụ thu theo khu vực và khung giờ.
- **Menu món ăn uống** — món có cỡ (size), topping và lựa chọn thêm, ghi chú đường/đá; mỗi món thuộc một trạm chế biến (bếp / bar / món lạnh).
- **Bếp & phục vụ** — gửi bếp theo đợt, in phiếu bếp/bar, màn hình bếp KDS, trạng thái món Chờ làm → Đang làm → Đã xong → Đã ra món, in tem dán ly.
- **Định lượng nguyên liệu** — khai công thức theo món và theo cỡ, nguyên liệu tự trừ kho khi thu tiền; món bán thành phẩm qua phiếu sản xuất; báo cáo chênh lệch kho thực tế – lý thuyết.
- **Báo cáo quán ăn** — doanh thu theo bàn/khu vực/giờ, lãi theo từng món, món bán chạy.
- **Sổ thuế quán ăn** — doanh thu tự tách 2 nhóm (dịch vụ ăn uống · hàng đóng gói bán kèm), xuất file XML nộp thuế.

Xem chi tiết: [Release v1.0.0](https://github.com/toolbox86/ppos-fnb-releases/releases/tag/v1.0.0)


## Vì sao chủ quán chọn PPOS-FnB?


- 📶 **Mất mạng, mất điện giữa chừng vẫn bán** — phần mềm chạy ngay trên máy của quán, không phụ thuộc internet hay máy chủ bên ngoài; điện thoại gọi món tại bàn qua Wi-Fi nội bộ của quán.
- 🔓 **Không bị ép thuê bao, dữ liệu không bị giữ làm con tin** — mua một lần dùng vĩnh viễn, hết gói vẫn bán bằng gói Free và xuất dữ liệu ra file bất cứ lúc nào.
- 🍳 **Đơn xuống bếp rõ ràng, không la hét gọi món** — phiếu bếp/bar in theo trạm, màn hình bếp KDS hiện món đang chờ, tem dán ly in tên khách.
- 🧮 **Biết lãi thật của từng món** — định lượng nguyên liệu trừ kho tự động khi thu tiền, giá vốn và biên lãi từng món hiện ngay trong báo cáo.
- ⭐ **Tích điểm & công nợ khách quen** — điểm tích lũy, ghi nợ và thu nợ từng phần như phần mềm bán lẻ.
- 🕐 **Chấm công & tính lương ngay trong phần mềm** — xếp ca, đơn từ, tăng ca và tính lương cho nhân viên quán (gói Pro).
- 🧾 **Thuế & hóa đơn điện tử lo trọn** — sổ thuế quán ăn tách 2 nhóm doanh thu, xuất XML; hóa đơn điện tử từ máy tính tiền qua SePay đáp ứng Nghị định 70/2025 (gói Pro).
