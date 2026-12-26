# MIND THE MINH Studio

**AI Video & Automation Workspace** là trang công cụ dành cho quy trình xử lý video MP4, xây dựng prompt AI và chuyển dữ liệu prompt sang Excel hoặc CSV. Ứng dụng chạy chủ yếu trong trình duyệt và có thể triển khai trên GitHub Pages.

## Tính năng

- **Công cụ PowerShell** hỗ trợ kiểm tra thư mục video, đổi tên, tìm file thiếu hoặc trùng, kiểm tra file lỗi và tạo lệnh xóa theo danh sách.
- **Tiện ích máy tính** tạo lệnh giữ màn hình sáng hoặc hẹn giờ tắt máy.
- **AI Prompt** cung cấp các mẫu phục vụ định dạng prompt, kiểm tra video và tạo ảnh nhân vật.
- **JSON Prompt V3.0** cung cấp hướng dẫn dự án, lệnh khởi tạo hồ sơ nhân vật và lệnh chạy prompt theo từng lô có thể tùy chỉnh bước nhảy.
- **Chuyển đổi dữ liệu** nhận mảng JSON và xuất tệp `.xlsx`, `.csv` hoặc `.json` ngay trong trình duyệt.
- **Chat AI** gửi câu hỏi tới Cloudflare Worker và hiển thị phản hồi trong khung chat.
- **Giao diện** hỗ trợ sáng/tối, tìm kiếm bằng `Ctrl+K` hoặc `Cmd+K`, danh mục, thẻ yêu thích và thu gọn hoặc mở rộng thẻ công cụ.

## Bắt đầu

### Mở trực tiếp

Tải các tệp của dự án về cùng một thư mục và mở `index.html` bằng trình duyệt hiện đại. Giữ `prompts_data.js`, `mindtheminh.png` và các tệp `.txt` ở cùng thư mục với `index.html` để nội dung và các liên kết hoạt động đầy đủ.

Không cần cài thư viện để sử dụng giao diện và các công cụ chuyển đổi. Một số trình duyệt có thể hạn chế clipboard hoặc lưu trữ khi mở bằng `file://`. Nếu gặp vấn đề, hãy chạy trang qua máy chủ cục bộ.

### Chạy trên máy chủ cục bộ

Nếu máy đã có Python, mở PowerShell tại thư mục dự án và chạy

```powershell
python -m http.server 8000
```

Sau đó truy cập `http://localhost:8000` trong trình duyệt. Nhấn `Ctrl+C` trong PowerShell để dừng máy chủ.

## Sử dụng công cụ PowerShell

1. Chọn danh mục hoặc tìm tên, số công cụ ở thanh trên cùng.
2. Nhập phạm vi hoặc thông số cần thiết, nếu công cụ yêu cầu.
3. Nhấn **Copy** để sao chép lệnh.
4. Mở PowerShell tại thư mục video và dán lệnh để chạy.

Một số lệnh có thể đổi tên, xóa tệp hoặc hẹn giờ tắt máy. Hãy đọc mô tả và kiểm tra lệnh cùng thư mục đích trước khi chạy. Bản thân trang tạo và sao chép lệnh, không tự chạy PowerShell trên máy.

## Quy trình JSON Prompt V3.0

1. Mở nhóm **JSON Prompt V3.0** và sao chép Master Prompt vào phần hướng dẫn của dự án AI bạn sử dụng.
2. Tải kịch bản RTF lên dự án AI, sau đó gửi lệnh ở **Bước 1** để lập danh sách scene và khóa hồ sơ nhân vật.
3. Ở **Bước 2**, nhập số bắt đầu, số kết thúc hoặc bước nhảy. Có thể chọn nhanh bước nhảy 10, 30 hoặc 50.
4. Dùng **Copy**, **Quay lại**, **Tiếp theo** hoặc **Copy & Tiếp theo** để làm việc theo từng lô. Nút Reset yêu cầu xác nhận khi đang ở sau prompt đầu tiên.

Phạm vi và bước nhảy hợp lệ được lưu trong `localStorage` khi trình duyệt cho phép. Các câu lệnh trong nhóm này là nội dung để gửi cho công cụ AI. Trang không tự đọc hay xử lý tệp RTF.

## Chuyển JSON sang Excel, CSV hoặc JSON

Tại công cụ **13. Chuyển JSON sang Excel (.xlsx) & CSV (.csv)**, dán một mảng JSON. Mỗi phần tử cần có trường `prompt`; trường `seconds` mặc định là `6` khi không có giá trị.

```json
[
  { "prompt": "PROMPT 001 — Mô tả cảnh", "seconds": 6 },
  { "prompt": "PROMPT 002 — Mô tả cảnh", "seconds": 6 }
]
```

Nhấn **Nối thêm vào danh sách gộp** để thêm nhiều lô. Khi tải, công cụ sử dụng cả dữ liệu đã gộp và dữ liệu hợp lệ đang còn trong ô nhập. Các mục được chuẩn hóa thành hai trường `prompt` và `seconds`; các trường khác không được giữ trong tệp xuất.

- Chọn định dạng tải riêng là JSON, Excel hoặc CSV. Có thể chọn dấu phân cách CSV trên giao diện.
- Điền mã dự án và phạm vi nếu muốn đặt tên theo nội dung của bạn. Nếu bỏ trống phạm vi, công cụ thử suy ra từ prompt đầu và cuối.
- Tệp JSON có dạng tên `PROJECT_Flow_RANGE_2columns.json`, ví dụ `SUOE_Flow_001-401_2columns.json`.
- Danh sách gộp chỉ nằm trong bộ nhớ trang và sẽ mất khi tải lại hoặc đóng trang. Hãy tải dữ liệu trước khi rời trang.

## Chat AI

Nhấn nút chat ở góc dưới bên phải để mở khung trò chuyện. Nhấn `Enter` để gửi hoặc `Shift+Enter` để xuống dòng. Có thể chọn câu hỏi gợi ý, trả lời một tin nhắn và dùng `Tab` để nhận gợi ý chữ mờ khi đang nhập.

Trang gửi yêu cầu `POST` tới Cloudflare Worker đang cấu hình trong `index.html`

```text
https://tight-snowflake-08cc.minhnc9504.workers.dev
```

Yêu cầu có kiểu `application/json` và nội dung dạng

```json
{ "message": "Nội dung câu hỏi" }
```

Chatbox hiển thị trường `reply` từ phản hồi JSON hoặc thông báo lỗi khi có trường `error`. Khi trả lời một tin nhắn, phần trích dẫn được gửi cùng câu hỏi trong trường `message`. Nội dung bạn gửi được chuyển đến Worker và có thể được xử lý bởi dịch vụ AI phía backend. Lịch sử chat hiện chỉ tồn tại trong phiên trang và không tự khôi phục sau khi tải lại.

Chat AI cần kết nối mạng, Worker hoạt động và CORS cho phép nguồn của trang. Backend và khóa API không nằm trong dự án này. Không đưa khóa API vào mã phía trình duyệt hoặc repository công khai.

## Dữ liệu prompt và bảo trì

Các nội dung prompt gốc được lưu trong các tệp văn bản. `prompts_data.js` là tệp được tạo sẵn để trang có thể tải nội dung ngay cả khi mở trực tiếp.

Sau khi chỉnh sửa một trong các tệp `master_v3.txt`, `excel.txt`, `check_rtf.txt`, `code_block_prompt.txt`, `nv_prompt.txt` hoặc `keep_awake_shutdown.txt`, hãy dùng Node.js chạy

```powershell
node build-prompts.cjs
```

Lệnh này tạo lại `prompts_data.js`. Khi cập nhật dự án, hãy đưa cả tệp nguồn đã sửa và tệp dữ liệu được tạo lại vào cùng bản cập nhật.

## Triển khai GitHub Pages

Đưa các tệp dự án cần thiết lên repository, sau đó cấu hình GitHub Pages xuất bản từ nhánh và thư mục chứa `index.html`. Khi trang được triển khai, kiểm tra logo, nội dung prompt và chức năng tải tệp. Nếu sử dụng chat, cấu hình Worker cho phép nguồn GitHub Pages của bạn và kiểm tra kết nối thực tế.

## Cấu trúc chính

```text
index.html               Giao diện và logic ứng dụng
prompts_data.js          Dữ liệu prompt được tạo sẵn cho trình duyệt
build-prompts.cjs        Tạo lại prompts_data.js từ các tệp nguồn
master_v3.txt            Hướng dẫn dự án JSON Prompt V3.0
check_rtf.txt            Prompt kiểm tra video và kịch bản
excel.txt                Prompt liên quan đến Excel và CSV
code_block_prompt.txt    Prompt định dạng code block
nv_prompt.txt            Prompt tạo ảnh nhân vật
keep_awake_shutdown.txt  Nội dung lệnh giữ sáng và hẹn giờ tắt máy
mindtheminh.png          Logo và favicon
excel.html               Trang công cụ Excel/CSV riêng
```

## Lưu trữ trên trình duyệt

Ứng dụng dùng `localStorage` để ghi nhớ một số tùy chọn như giao diện, thẻ yêu thích và tiến độ JSON V3.0. Có thể xem lại thông báo tại **Tùy chọn lưu trữ** ở chân trang. Nếu trình duyệt chặn lưu trữ, các tùy chọn chỉ được giữ trong phiên hiện tại.

## Tác giả

Created by [Cong Minh Nguyen](https://www.facebook.com/congminhnguyenn).
