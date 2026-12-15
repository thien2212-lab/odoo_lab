# Odoo Lab - Bài làm cá nhân
- **Sinh viên thực hiện:** Nguyễn Duy Thiên
- **MSSV:** 092207005877
- **Môn học:** Công nghệ phần mềm

## 1. Mục đích của Repository
Repository này lưu trữ cấu hình hạ tầng Docker và mã nguồn các custom module để triển khai hệ thống **Odoo 19.0 Community**, giúp các thành viên trong nhóm có thể clone về và dựng lại môi trường đồng nhất.

## 2. Những thành phần ĐƯA vào Git (Commit)
| Thành phần | Lý do quản lý trong Git |
| :--- | :--- |
| `compose.yaml` | Định nghĩa các service (`odoo:19.0`, `postgres:15`), mạng và volume để tái lập môi trường. |
| `.env.example` | File mẫu biến môi trường (user DB, port) với mật khẩu giả để thành viên tự cấu hình. |
| `config/odoo.conf.example` | File mẫu cấu hình Odoo (`addons_path`, `data_dir`, `workers`), không chứa `admin_passwd` thật. |
| `addons/` | Chứa toàn bộ mã nguồn các custom modules tự phát triển (`lab_sale_extension`). |
| `.gitignore` | Quy định danh sách các tệp nhạy cảm và tệp tạm bị loại trừ khỏi Git. |
| `README.md` | Tài liệu hướng dẫn cài đặt và vận hành dự án cho nhóm. |

## 3. Những thành phần KHÔNG đưa vào Git (Ignore)
| Thành phần | Lý do loại trừ |
| :--- | :--- |
| `.env` và `config/odoo.conf` | Chứa mật khẩu kết nối PostgreSQL và mật khẩu quản trị (`admin_passwd`) thật, đưa lên Git sẽ làm lộ thông tin bảo mật. |
| Database & Filestore (`db_data`, `odoo_data`) | Dữ liệu nghiệp vụ và tệp đính kèm được lưu trên Docker Named Volumes, dung lượng lớn và chứa dữ liệu vận hành. |
| Mã nguồn lõi Odoo (Odoo Core) | Đã được đóng gói cố định trong Docker image `odoo:19.0`, không sửa trực tiếp core. |
| `backups/`, `*.sql`, `*.dump` | Các bản sao lưu dữ liệu dung lượng lớn, không lưu trong kho mã nguồn. |
| `__pycache__/`, `*.pyc`, `.vscode/` | Tệp biên dịch tạm của Python và cấu hình cá nhân của IDE. |

## 4. Hướng dẫn dựng lại hệ thống từ Repo
1. Clone repository về máy: `git clone <URL_REPO_GITHUB_CUA_BAN>`
2. Tạo file cấu hình thật từ file mẫu và thay đổi mật khẩu mạnh:
   - Copy `.env.example` thành `.env`
   - Copy `config/odoo.conf.example` thành `config/odoo.conf`
3. Khởi chạy hệ thống bằng Docker Compose: `docker compose up -d`
4. Truy cập trình duyệt tại địa chỉ: `http://localhost:8069`

## 5. Tài liệu tham khảo
- Tài liệu *Odoo 19 ERP Docker Custom Module Guide* (tài liệu giảng viên cung cấp).
