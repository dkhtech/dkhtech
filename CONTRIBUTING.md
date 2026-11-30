Dưới đây là bộ quy tắc (Git Workflow & Contribution Guidelines) được soạn gọn gàng, rõ ràng để bạn có thể gửi cho team hoặc dán trực tiếp vào file `CONTRIBUTING.md` / tin nhắn ghim trên nhóm chat.

---

# QUY TRÌNH LÀM VIỆC VỚI GITHUB & QUẢN LÝ TASK

## 1. Quản lý Task trên GitHub Project

* Tất cả công việc đều phải được cập nhật trên **GitHub Project** đã tạo sẵn của team để Leader theo dõi tiến độ.
* **Khi bắt đầu làm:** Chuyển thẻ task sang cột **In Progress** (Đang làm).
* **Khi đã tạo PR:** Chuyển thẻ task sang cột **In Branch** (Chờ duyệt) hoặc cập nhật trạng thái tương ứng.
* **Khi hoàn thành (PR đã merge):** Đảm bảo task nằm ở cột **Done** (Hoàn thành).

---

## 2. Quy tắc tạo Branch (Nhánh làm việc)

* **Tuyệt đối không** code và push trực tiếp lên nhánh chính (`main`).
* Khi bắt đầu một task mới, luôn checkout về `main`, kéo code mới nhất (`git pull origin main`), sau đó tạo một nhánh mới.
* **Cấu trúc tên nhánh:** `<loại-nhánh>/<mô-tả-ngắn-gọn>`
* **Yêu cầu:** Viết bằng **tiếng Anh**, chữ thường, nối với nhau bằng dấu gạch ngang (`-`), đọc vào là hiểu ngay mục đích của nhánh.

| Prefix (Tiền tố) | Khi nào dùng? | Ví dụ chuẩn |
| --- | --- | --- |
| **`feat/`** | Phát triển tính năng mới, màn hình mới, hoặc nâng cấp chức năng. | `feat/user-login-page`<br>

<br>`feat/export-excel-report` |
| **`bug/`** hoặc **`fix/`** | Sửa lỗi phát sinh trong quá trình dev hoặc test. | `bug/fix-sidebar-collapse`<br>

<br>`fix/cart-total-calculation` |
| **`hotfix/`** | Sửa lỗi nghiêm trọng, khẩn cấp đang xảy ra trên bản chạy thật (Production). | `hotfix/payment-gateway-crash` |
| **`refactor/`** | Tối ưu lại cấu trúc code, dọn dẹp code cũ nhưng **không** làm thay đổi tính năng. | `refactor/auth-service-logic` |
| **`chore/`** | Các việc lặt vặt: cài đặt thư viện, cập nhật config, chỉnh sửa file hệ thống. | `chore/update-tailwind-config` |
| **`docs/`** | Viết hoặc cập nhật tài liệu hướng dẫn (README, API docs...). | `docs/update-setup-guide` |
| **`style/`** | Chỉnh sửa thuần về giao diện CSS/UI, format code (không đụng đến logic). | `style/responsive-mobile-header` |

---

## 3. Quy tắc Commit Message

* Chỉ commit và push code lên nhánh cá nhân vừa tạo (`git push origin <tên-nhánh>`).
* **Cấu trúc commit:** `<type>: <nội dung commit>`
* **Yêu cầu:** Phần `<type>` bắt buộc viết đúng chuẩn tiếng Anh; phần `<nội dung>` **được phép viết tiếng Việt có dấu** (hoặc tiếng Anh) sao cho ngắn gọn, rõ ràng việc đã làm.

| Type | Khi nào dùng? | Ví dụ chuẩn |
| --- | --- | --- |
| **`feat`** | Thêm một tính năng mới hoặc hoàn thiện một phần của tính năng. | `feat: thêm chức năng đăng nhập bằng Google` |
| **`bug`** hoặc **`fix`** | Sửa một lỗi cụ thể nào đó. | `fix: sửa lỗi không lưu trạng thái đóng mở sidebar` |
| **`refactor`** | Sửa lại code cho sạch/tối ưu hơn (không thêm tính năng, không sửa bug). | `refactor: tách component form nhập liệu cho gọn` |
| **`style`** | Sửa lỗi giao diện, căn chỉnh CSS, format lại code (dấu cách, xuống dòng). | `style: căn chỉnh lại khoảng cách nút bấm trên mobile` |
| **`chore`** | Cập nhật package, cấu hình môi trường, build tools... | `chore: cài đặt thư viện lucide-react` |
| **`docs`** | Thêm hoặc sửa tài liệu. | `docs: bổ sung hướng dẫn chạy project dưới local` |
| **`perf`** | Cải thiện hiệu năng (tốc độ tải trang, giảm giật lag, tối ưu query). | `perf: tối ưu tốc độ load danh sách sản phẩm` |

> **Lưu ý:** Chia nhỏ commit theo từng đầu việc hoàn chỉnh, tránh dồn cả ngày code vào 1 commit chung chung kiểu `fix: sửa vài chỗ`.

---

## 4. Quy trình Tạo Pull Request (PR) & Merge Code

1. **Kiểm tra trước khi đẩy code:** Chạy thử ở local, đảm bảo không có lỗi build, không còn `console.log` thừa và code chạy đúng yêu cầu.
2. **Push code:** Đẩy nhánh hiện tại lên GitHub (`git push origin <tên-nhánh>`).
3. **Tạo Pull Request (PR):**
* Vào GitHub tạo PR từ nhánh của bạn vào nhánh **`main`** (hoặc nhánh `dev` nếu team có dùng).
* Đặt tiêu đề PR rõ ràng (có thể lấy theo tên task hoặc commit chính).
* Mô tả ngắn gọn trong phần Description: *Đã làm gì, có lưu ý gì đặc biệt khi test không* (có thể đính kèm ảnh/video quay màn hình nếu làm UI).


4. **Báo cáo Leader:** Copy link PR gửi vào nhóm chat và tag tên Leader để review.
5. **Chờ duyệt & Merge:**
* Nếu Leader yêu cầu sửa lại (Request changes): Sửa trực tiếp trên nhánh đó, commit và push lên lại (PR sẽ tự động cập nhật).
* Nếu đạt yêu cầu: **Leader sẽ là người trực tiếp bấm Merge** vào nhánh chính (member không tự ý bấm merge).
