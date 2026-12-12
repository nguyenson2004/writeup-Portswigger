# PortSwigger Web Security Academy Writeups

Tổng hợp ghi chép, phân tích kỹ thuật và quy trình kiểm thử các bài Lab trên **PortSwigger Web Security Academy**.

---

## 🎯 Mục tiêu học tập

- Nắm vững bản chất kỹ thuật và nguyên nhân gốc rễ (Root Cause) của các lỗ hổng bảo mật web phổ biến.
- Rèn luyện quy trình kiểm thử có hệ thống với **Burp Suite** và **Browser DevTools**.
- Chuẩn hóa cách viết báo cáo lỗ hổng (Entry point, Impact, Proof of Concept, Remediation) phục vụ công việc Pentester / AppSec.

---

## 🛠️ Công cụ sử dụng

- **Burp Suite** (Community / Professional)
- **Browser DevTools** (Chrome / Firefox)
- **curl / Python** (hỗ trợ tái hiện và kiểm chứng request)

---

## 📂 Danh sách chủ đề

| # | Chủ đề | Thư mục |
| --- | --- | --- |
| 01 | SQL Injection | [01-SQL-Injection](./01-SQL-Injection/) |
| 02 | Cross-Site Scripting (XSS) | [02-Cross-Site-Scripting](./02-Cross-Site-Scripting/) |
| 03 | Cross-Site Request Forgery (CSRF) | [03-CSRF](./03-CSRF/) |
| 04 | Authentication | [04-Authentication](./04-Authentication/) |
| 05 | Access Control | [05-Access-Control](./05-Access-Control/) |
| 06 | Path Traversal | [06-Path-Traversal](./06-Path-Traversal/) |
| 07 | File Upload Vulnerabilities | [07-File-Upload](./07-File-Upload/) |
| 08 | OS Command Injection | [08-OS-Command-Injection](./08-OS-Command-Injection/) |
| 09 | XML External Entity (XXE) | [09-XXE](./09-XXE/) |
| 10 | Server-Side Request Forgery (SSRF) | [10-SSRF](./10-SSRF/) |
| 11 | Request Smuggling | [11-Request-Smuggling](./11-Request-Smuggling/) |
| 12 | WebSockets | [12-WebSockets](./12-WebSockets/) |
| 13 | JWT Attacks | [13-JWT](./13-JWT/) |
| 14 | OAuth Authentication | [14-OAuth](./14-OAuth/) |
| 15 | Cross-Origin Resource Sharing (CORS) | [15-CORS](./15-CORS/) |
| 16 | Clickjacking | [16-Clickjacking](./16-Clickjacking/) |
| 17 | DOM-Based Vulnerabilities | [17-DOM-Based-Vulnerabilities](./17-DOM-Based-Vulnerabilities/) |
| 18 | Information Disclosure | [18-Information-Disclosure](./18-Information-Disclosure/) |
| 19 | Business Logic Vulnerabilities | [19-Business-Logic](./19-Business-Logic/) |
| 20 | Web Cache Poisoning | [20-Web-Cache-Poisoning](./20-Web-Cache-Poisoning/) |
| 21 | Web Cache Deception | [21-Web-Cache-Deception](./21-Web-Cache-Deception/) |
| 22 | HTTP Host Header Attacks | [22-HTTP-Host-Header](./22-HTTP-Host-Header/) |
| 23 | HTTP Request Smuggling | [23-HTTP-Request-Smuggling](./23-HTTP-Request-Smuggling/) |
| 24 | Insecure Deserialization | [24-Insecure-Deserialization](./24-Insecure-Deserialization/) |
| 25 | GraphQL API Vulnerabilities | [25-GraphQL](./25-GraphQL/) |
| 26 | Web LLM Attacks | [26-Web-LLM-Attacks](./26-Web-LLM-Attacks/) |
| 27 | Miscellaneous | [27-Miscellaneous](./27-Miscellaneous/) |

---

## 📊 Tiến độ hoàn thành (Tóm tắt)

Chi tiết toàn bộ 27 chủ đề xem tại [PROGRESS.md](./PROGRESS.md).

| Topic | Apprentice | Practitioner | Expert |
| --- | --- | --- | --- |
| SQL Injection | 0/ | 0/ | 0/ |
| XSS | 0/ | 0/ | 0/ |
| CSRF | 0/ | 0/ | 0/ |
| SSRF | 0/ | 0/ | 0/ |
| Authentication | 0/ | 0/ | 0/ |

*(Các mẫu số được cập nhật theo số lượng Lab thực tế của từng chủ đề trên Academy).*

---

## 📝 Quy tắc tổ chức & Mẫu Writeup

- Mỗi chủ đề chia thành 3 cấp độ: `Apprentice/`, `Practitioner/`, `Expert/`.
- Mỗi bài Lab nằm trong thư mục đánh số thứ tự (ví dụ `01-Lab-name/`), gồm `README.md` và thư mục `images/` chứa ảnh minh chứng.
- Sử dụng mẫu chuẩn tại [TEMPLATE.md](./TEMPLATE.md) khi tạo writeup mới.

---

## 📚 Tài liệu tham khảo

- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [OWASP Web Security Testing Guide (WSTG)](https://owasp.org/www-project-web-security-testing-guide/)
