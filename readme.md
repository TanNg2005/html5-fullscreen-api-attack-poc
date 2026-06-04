# HTML5 Fullscreen API Attack - Phishing Simulation Demo

Dự án này là một bản thử nghiệm (Proof of Concept - PoC) minh họa kỹ thuật tấn công giả lập giao diện (UI Spoofing/Phishing) bằng cách khai thác tính năng **HTML5 Fullscreen API**. 

*Dự án được chỉnh sửa và tối ưu hóa bởi Nhóm 8 cho môn học An Toàn Web (Web Security).*

---

## 1. Giới thiệu
Kỹ thuật tấn công này tận dụng API hiển thị toàn màn hình của HTML5 để đánh lừa người dùng. Khi người dùng click vào một liên kết mồi nhử (ví dụ: dẫn đến Facebook), trang web sẽ chuyển sang chế độ toàn màn hình và hiển thị một giao diện trình duyệt giả lập hoàn hảo (bao gồm thanh địa chỉ hiển thị URL thật của Facebook, thanh menu OS X hoặc Windows). 

Khi người dùng tương tác với trang web giả lập này, hệ thống sẽ kích hoạt một thông báo cảnh báo (Rickroll) để chứng minh rằng họ đã bị lừa và có thể bị đánh cắp thông tin nếu đây là cuộc tấn công thực tế.

---

## 2. Tính năng
* **Tự động nhận diện thiết bị:** Tự động phát hiện hệ điều hành (Windows, macOS, Linux) và trình duyệt (Chrome, Firefox, Safari) của người dùng để hiển thị giao diện giả lập tương ứng.
* **Tự động căn chỉnh độ phân giải:** Xử lý hiển thị linh hoạt với mọi độ phân giải màn hình thông qua CSS fluid UI.
* **Preload hình ảnh ngầm:** Tải trước các tài nguyên hình ảnh dưới nền để tránh hiện tượng nhấp nháy giao diện khi cuộc tấn công bắt đầu.
* **Payload hài hước (Rickroll):** Phát âm thanh và hình ảnh Rickroll cùng thông tin nhóm thực hiện khi phát hiện tương tác của người dùng trên giao diện giả.

---

## 3. Cấu trúc thư mục
* `index.html`: Giao diện chính của ứng dụng và các vùng chứa spoofing.
* `css/`: Chứa file định dạng phong cách giao diện và hiệu ứng Facebox.
* `js/`: Chứa mã nguồn điều khiển chính (`script.js`), bộ nhận diện trình duyệt và shim API.
* `img/`: Tài nguyên hình ảnh giả lập giao diện trình duyệt và các tệp Payload động (`Rickroll.gif`, `valak.gif`).
* `sound/`: File âm thanh Payload (`rickroll.mp3`).

---

## 4. Hướng dẫn chạy dự án

### Cách 1: Chạy trực tiếp (Đơn giản nhất)
Bạn chỉ cần click đúp vào file `index.html` để chạy trực tiếp trên trình duyệt của mình. 

### Cách 2: Chạy bằng Local Server (Khuyên dùng để chạy ổn định hơn)
Để tránh các chính sách bảo mật CORS của trình duyệt đối với giao thức `file://`, bạn nên chạy dự án qua một máy chủ cục bộ:

* **Sử dụng Python (đã cài sẵn Python):**
  Mở Terminal/PowerShell tại thư mục dự án và chạy lệnh:
  ```bash
  python -m http.server 8000
  ```
  Sau đó truy cập địa chỉ: [http://localhost:8000](http://localhost:8000)

* **Sử dụng Node.js (nếu có Node.js):**
  Cài đặt công cụ `http-server` toàn cục và khởi chạy:
  ```bash
  npm install -g http-server
  http-server -p 8000
  ```
  Sau đó truy cập địa chỉ: [http://localhost:8000](http://localhost:8000)

---

## 5. Lưu ý quan trọng (Disclaimer)
> [!WARNING]
> **Mục đích giáo dục:** Dự án này chỉ được thực hiện nhằm mục đích học tập, nghiên cứu và nâng cao nhận thức về an toàn thông tin web. Nghiêm cấm sử dụng mã nguồn này cho các mục đích lừa đảo hoặc gây hại thực tế.

> [!NOTE]
> **Cơ chế phòng thủ của trình duyệt hiện đại:** Các trình duyệt hiện đại ngày nay đã bổ sung cơ chế bảo mật nghiêm ngặt. Khi một trang web tự động chuyển sang chế độ toàn màn hình, trình duyệt sẽ hiển thị một thông báo nổi không thể bị chặn bởi code (ví dụ: *"Nhấn Esc để thoát chế độ toàn màn hình"*). Đây là cách các trình duyệt giúp người dùng nhận biết họ đang ở chế độ toàn màn hình để phòng tránh đòn tấn công này.
