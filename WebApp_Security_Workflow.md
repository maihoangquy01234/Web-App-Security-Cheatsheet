# 🔒 Quy Trình Kiểm Thử Ứng Dụng Web (Web Application Security)

Đây là bảng tổng hợp các công cụ và lệnh mẫu được tổ chức theo các giai đoạn kiểm thử bảo mật ứng dụng Web.

| Giai đoạn | Mục tiêu | Công cụ (Tool) | Các bước thực hiện & Lệnh mẫu (Commands) |
| :--- | :--- | :--- | :--- |
| **1. Thu thập thông tin (Recon)** | Thu thập nhanh thông tin đầu vào, xác định các cổng/mục tiêu Web đang hoạt động. | **httpx**, **katana** | 1. **Xác định các mục tiêu HTTP/S:** (Giả sử có file `targets.txt` chứa IP/domain)<br>`cat targets.txt \| httpx -silent -title -status-code -ports 80,443,8080 -o live_targets.txt`<br>2. **Thu thập URL thụ động:**<br>`katana -u http://target.com -jc -rl 5 -silent -o collected_urls.txt` |
| **2. Khám phá & Fuzzing (Discovery & Fuzzing)** | Tìm kiếm các thư mục/file ẩn, điểm cuối (endpoints) và các tham số (parameters) tiềm năng. | **gobuster**, **feroxbuster**, **dirsearch**, **dirb**, **ffuf** | 1. **Fuzzing thư mục/file (Nhanh):**<br>`gobuster dir -u http://target.com -w /path/to/wordlist.txt -t 50`<br>2. **Fuzzing thư mục/file (Tối ưu):**<br>`feroxbuster --url http://target.com --wordlist /path/to/wordlist.txt -t 50`<br>3. **Fuzzing nâng cao (Variables/Params):**<br>`ffuf -w /path/to/wordlist.txt -u http://target.com/FUZZ` |
| **3. Khám phá Tham số (Parameter Discovery)** | Tìm kiếm các tham số URL tiềm năng để kiểm tra các lỗ hổng dựa trên Input. | **arjun**, **paramspider** | 1. **Tìm kiếm tham số (Từ nguồn công khai/Archive):**<br>`paramspider -d target.com -o params.txt`<br>2. **Tìm kiếm tham số (Chủ động):**<br>`arjun -u http://target.com/index.php` |
| **4. Phân tích Tường lửa (WAF Analysis)** | Xác định xem mục tiêu có đang được bảo vệ bởi Tường lửa Ứng dụng Web (WAF) hay không. | **wafw00f** | 1. **Kiểm tra WAF:**<br>`wafw00f http://target.com` |
| **5. Quét Lỗ hổng Tự động (Scanning)** | Thực hiện các bài kiểm tra lỗ hổng tự động và sơ bộ. | **nikto**, **wpscan** | 1. **Quét lỗi cấu hình/phiên bản:**<br>`nikto -h http://target.com`<br>2. **Quét CMS (WordPress):**<br>`wpscan --url http://target.com --enumerate vp,vt` (Nếu mục tiêu là WordPress) |
| **6. Khai thác Lỗ hổng Cụ thể (Vulnerability Exploitation)** | Tấn công cụ thể vào các lỗ hổng Injection (SQLi) và Cross-Site Scripting (XSS). | **sqlmap**, **dalfox** | 1. **Kiểm tra SQL Injection:** (Sử dụng URL từ bước 3)<br>`sqlmap -u "http://target.com/page.php?id=1" --batch --risk 3 --level 3`<br>2. **Kiểm tra XSS (Dựa trên tham số):**<br>`dalfox url http://target.com/page.php?param=injecthere` |

### 4. Lưu Thay đổi (Commit)

1.  Cuộn xuống cuối trang.
2.  Nhập một thông điệp Commit (ví dụ: `Add Web App Security Workflow`).
3.  Nhấn **"Commit new file"** (hoặc **"Commit changes"**).

Sau khi hoàn thành, file Markdown của bạn sẽ được hiển thị dưới dạng bảng rõ ràng và dễ dàng tham khảo trên trang GitHub.
