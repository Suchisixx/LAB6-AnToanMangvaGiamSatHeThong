# LAB 6 - AN TOÀN MẠNG VÀ GIÁM SÁT HỆ THỐNG

- **Họ và tên:** Vũ Bá Lực
- **MSSV:** 1150080104
- **Lớp:** 11-ĐH-THMT
- **Học phần:** Thực hành Bảo mật thông tin nâng cao

---

## 1. Cấu trúc thư mục

- `requirements.txt`: Danh sách thư viện (`scapy`, `requests`, `psutil`, `python-telegram-bot`).
- Cơ bản & kiểm tra môi trường: `hello.py`, `python_co_ban.py`, `kiem_tra_moi_truong.py`.
- `webserver/`:
  - `webserver_b1.py` (Bậc 1: trả văn bản thuần).
  - `webserver.py` (Bậc 2: phân nhánh `/`, `/admin` trả `200`, đường dẫn khác trả `404`).
  - `index.html`, `admin.html`, `webserver-html.py` (Bậc 3: đọc và trả tệp HTML UTF-8).
- `netscanner/network_scanner.py`: Bài 02 - gửi ARP hỏi địa chỉ MAC của Default Gateway trên mạng riêng.
- `netcapture/network_capture.py`: Bài 03 - bắt gói TCP trên giao diện Loopback tại cổng `LAB6_PORT` (mặc định `8080`).
- `portscanner/port_scanner.py`: Bài 04 - kiểm tra trạng thái cổng (`80`, `443`, `8080`) trên `127.0.0.1` (`OPEN` / `CLOSED (refused)` / `UNKNOWN`).
- `icmp/`:
  - `icmp_listen.py`: Bài 05A - bắt cặp Echo Request (`Type=8`) và Echo Reply (`Type=0`) trên loopback, lưu `icmp_original.pcap`.
  - `icmp_change.py`: Bài 05B - chỉnh sửa bản sao ICMP ngoại tuyến (`LAB6_MODIFIED`), tính lại `len` và `chksum`, lưu `icmp_modified.pcap` (không truyền lên mạng).
- `monitor/`:
  - `monitor_b1.py`, `monitor.py`: Bài 06A - đo CPU, RAM, Disk, Network, tiến trình và ghi 3 mẫu vào `system_monitor.log`.
  - `get_chat_id.py`, `send_test.py`, `monitor-bot.py`: Bài 06B–D - lấy Chat ID, gửi thử và gửi 3 mẫu CPU/RAM qua Telegram Bot (nhập Token/Chat ID ẩn khi chạy).
  - `monitor-bot-offline.py`: Bài 06E - nhánh ngoại tuyến in 3 mẫu tại máy không cần Telegram.
  - `monitor-bot-disk.py`: Bản mở rộng thêm thông số Disk (%).
- `mo_rong/port_gui.py`: Giao diện Tkinter kiểm tra 3 cổng trên `127.0.0.1`.

---

## 2. Yêu cầu môi trường

- **Python 3.12+** (đã cấu hình với Python 3.13.2)
- **Visual Studio Code** (cài extension Python của Microsoft)
- **Npcap** (cho Bài 02, 03 và 05)

---

## 3. Hướng dẫn cài đặt và chạy chương trình

Mở thư mục `Lab06` bằng **Visual Studio Code**, mở Terminal PowerShell và thực hiện:

1. **Tạo môi trường ảo và cài thư viện:**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   .\.venv\Scripts\python.exe -m pip check
   ```
2. **Kiểm tra môi trường:**
   ```powershell
   .\.venv\Scripts\python.exe .\kiem_tra_moi_truong.py
   ```
3. **Chạy lần lượt các bài thực hành:**
   - **Bài 01 (Web Server):** `.\.venv\Scripts\python.exe .\webserver\webserver-html.py` → mở `http://127.0.0.1:8080/`, `/admin`, `/missing`.
   - **Bài 02 (ARP Gateway):** `.\.venv\Scripts\python.exe .\netscanner\network_scanner.py` → đối chiếu MAC với `arp -a`.
   - **Bài 03 (Bắt gói TCP):** Giữ `webserver-html.py` ở Terminal A, chạy `.\.venv\Scripts\python.exe .\netcapture\network_capture.py` ở Terminal B rồi mở `http://127.0.0.1:8080/admin` bằng tab ẩn danh.
   - **Bài 04 (Quét cổng):** Chạy `.\.venv\Scripts\python.exe .\portscanner\port_scanner.py` trước và sau khi nhấn `Ctrl+C` dừng server.
   - **Bài 05 (Ping & ICMP):** Terminal A chạy `.\.venv\Scripts\python.exe .\icmp\icmp_listen.py`, Terminal B chạy `ping -n 3 127.0.0.1`, sau đó chạy `.\.venv\Scripts\python.exe .\icmp\icmp_change.py`.
   - **Bài 06 (Giám sát & Thông báo):** Chạy `.\.venv\Scripts\python.exe .\monitor\monitor.py` để ghi `system_monitor.log`, sau đó chạy `.\.venv\Scripts\python.exe .\monitor\monitor-bot.py` (Telegram) hoặc `.\.venv\Scripts\python.exe .\monitor\monitor-bot-offline.py` (ngoại tuyến).
