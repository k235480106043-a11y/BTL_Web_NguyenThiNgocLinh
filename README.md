<div align="center">

### TRƯỜNG ĐẠI HỌC KỸ THUẬT CÔNG NGHIỆP THÁI NGUYÊN
### KHOA ĐIỆN TỬ
#### BỘ MÔN: CÔNG NGHỆ THÔNG TIN
-----------------------

<br>

<img src="./images/logo_tnut.png" width="145" alt="Logo Trường Đại học Kỹ thuật Công nghiệp Thái Nguyên">

<br><br>

# BÀI TẬP LỚN
## PHÁT TRIỂN ỨNG DỤNG TRÊN NỀN WEB

<br>

### ĐỀ TÀI:
### TRIỂN KHAI HẠ TẦNG WEB ĐA TÊN MIỀN VÀ DỊCH VỤ API VỚI DOCKER

<br><br>

| | | |
| :--- | :---: | :--- |
| **GIÁO VIÊN HƯỚNG DẪN** | **:** | **TS. ĐỖ DUY CỐP** |
| **SINH VIÊN THỰC HIỆN** | **:** | **NGUYỄN THỊ NGỌC LINH** |
| **MSSV** | **:** | **K235480106043** |
| **LỚP** | **:** | **K59KTP.K01** |

<br><br>

**Thái Nguyên, năm 2026**

</div>

<div style="page-break-after: always;"></div>

## THÔNG TIN SINH VIÊN VÀ SẢN PHẨM

| Thông tin | Chi tiết |
| :--- | :--- |
| **Họ và tên** | Nguyễn Thị Ngọc Linh |
| **Mã sinh viên** | K235480106043 |
| **Lớp** | K59KTP.K01 |
| **Học phần** | Phát triển ứng dụng trên nền web |
| **Giảng viên hướng dẫn** | TS. Đỗ Duy Cốp |
| **Kho lưu trữ GitHub** | [https://github.com/k235480106043-a11y/BTL_Web_NguyenThiNgocLinh](https://github.com/k235480106043-a11y/BTL_Web_NguyenThiNgocLinh) |
| **Tên miền Website 1** | [https://ntngoclinh.id.vn](https://ntngoclinh.id.vn) |
| **Tên miền Website 2** | [https://web2.ntngoclinh.id.vn](https://web2.ntngoclinh.id.vn) |

<div style="page-break-after: always;"></div>

## MỤC LỤC

- [LỜI NÓI ĐẦU](#lời-nói-đầu)
- [CHƯƠNG 1. XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN](#chương-1-xây-dựng-hạ-tầng-máy-chủ-và-triển-khai-đa-tên-miền)
  - [1.1. Cơ sở lý thuyết](#11-cơ-sở-lý-thuyết)
    - [1.1.1. Ảo hóa và WSL2](#111-ảo-hóa-và-wsl2)
    - [1.1.2. Docker và Docker Compose](#112-docker-và-docker-compose)
    - [1.1.3. Tên miền và DNS](#113-tên-miền-và-dns)
    - [1.1.4. Nginx: web server, Virtual Host và Reverse Proxy](#114-nginx-web-server-virtual-host-và-reverse-proxy)
    - [1.1.5. Cloudflare Tunnel (cloudflared)](#115-cloudflare-tunnel-cloudflared)
    - [1.1.6. MariaDB và phpMyAdmin](#116-mariadb-và-phpmyadmin)
    - [1.1.7. Sơ đồ kiến trúc hệ thống](#117-sơ-đồ-kiến-trúc-hệ-thống)
  - [1.2. Các bước thực hiện](#12-các-bước-thực-hiện)
    - [1.2.1. Chuẩn bị môi trường Linux trên WSL2](#121-chuẩn-bị-môi-trường-linux-trên-wsl2)
    - [1.2.2. Cài đặt Docker Engine và Docker Compose](#122-cài-đặt-docker-engine-và-docker-compose)
    - [1.2.3. Triển khai 5 dịch vụ bằng Docker Compose](#123-triển-khai-5-dịch-vụ-bằng-docker-compose)
    - [1.2.4. Cấu hình Nginx cho hai website trên hai tên miền](#124-cấu-hình-nginx-cho-hai-website-trên-hai-tên-miền)
    - [1.2.5. Kết nối tên miền thật qua Cloudflare Tunnel](#125-kết-nối-tên-miền-thật-qua-cloudflare-tunnel)
  - [1.3. Lỗi gặp phải và cách xử lý (Bài tập 1)](#13-lỗi-gặp-phải-và-cách-xử-lý-bài-tập-1)
- [CHƯƠNG 2. XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API](#chương-2-xây-dựng-và-tích-hợp-dịch-vụ-api)
  - [2.1. Cơ sở lý thuyết](#21-cơ-sở-lý-thuyết)
    - [2.1.1. RESTful API và các phương thức HTTP](#211-restful-api-và-các-phương-thức-http)
    - [2.1.2. Định dạng dữ liệu JSON](#212-định-dạng-dữ-liệu-json)
    - [2.1.3. Node-RED và lập trình theo luồng](#213-node-red-và-lập-trình-theo-luồng)
    - [2.1.4. Cookie và phiên đăng nhập](#214-cookie-và-phiên-đăng-nhập)
    - [2.1.5. Same-Origin Policy, CORS và Mixed Content](#215-same-origin-policy-cors-và-mixed-content)
    - [2.1.6. Fetch API và xử lý bất đồng bộ](#216-fetch-api-và-xử-lý-bất-đồng-bộ)
  - [2.2. Các bước thực hiện](#22-các-bước-thực-hiện-1)
    - [2.2.1. Xây dựng Backend API trên Node-RED](#221-xây-dựng-backend-api-trên-node-red)
    - [2.2.2. Chuyển tiếp API qua Nginx Reverse Proxy](#222-chuyển-tiếp-api-qua-nginx-reverse-proxy)
    - [2.2.3. Tích hợp Frontend gọi API](#223-tích-hợp-frontend-gọi-api)
    - [2.2.4. Kiểm thử API và phiên đăng nhập](#224-kiểm-thử-api-và-phiên-đăng-nhập)
  - [2.3. Lỗi gặp phải và cách xử lý (Bài tập 2)](#23-lỗi-gặp-phải-và-cách-xử-lý-bài-tập-2)
- [CHƯƠNG 3. TỔNG KẾT](#chương-3-tổng-kết)
  - [3.1. Kết quả đạt được](#31-kết-quả-đạt-được)
  - [3.2. Ưu điểm và hạn chế](#32-ưu-điểm-và-hạn-chế)
  - [3.3. Hướng phát triển](#33-hướng-phát-triển)
  - [3.4. Kiến thức và kỹ năng rút ra](#34-kiến-thức-và-kỹ-năng-rút-ra)


<div style="page-break-after: always;"></div>

## DANH MỤC HÌNH ẢNH VÀ BẢNG BIỂU

### Danh mục hình ảnh

- Hình 1.1: Sơ đồ kiến trúc tổng thể hệ thống
- Hình 1.2: Trạng thái 5 container sau khi chạy `docker compose up -d`
- Hình 1.3: Cloudflare Tunnel baitaptonghop ở trạng thái Healthy với 2 tên miền
- Hình 1.4: Website 1 chạy trên tên miền ntngoclinh.id.vn
- Hình 1.5: Website 2 chạy độc lập trên tên miền web2.ntngoclinh.id.vn
- Hình 2.1: Các luồng API trong Node-RED (localhost:1880)
- Hình 2.2: Website 1 hiển thị dữ liệu từ API /api/tacke qua tên miền thật

### Danh mục bảng

- Bảng 1.1: Các khái niệm cơ bản trong Docker
- Bảng 1.2: Một số lệnh Docker Compose dùng trong bài
- Bảng 1.3: Năm dịch vụ trong docker-compose.yml
- Bảng 2.1: Phương thức HTTP sử dụng trong bài
- Bảng 2.2: Mã trạng thái HTTP thường gặp
- Bảng 2.3: Vai trò các node Node-RED sử dụng
- Bảng 2.4: Danh sách endpoint của API
- Bảng 3.1: Đánh giá ưu điểm và hạn chế của hệ thống

<div style="page-break-after: always;"></div>

## LỜI NÓI ĐẦU

&emsp;&emsp;Sản phẩm web được viết ra thường chỉ chạy trên máy của người viết, qua địa chỉ localhost. Muốn người khác truy cập được thì cần có máy chủ, tên miền và HTTPS. Muốn dễ bảo trì thì các thành phần như web server, API, cơ sở dữ liệu nên chạy thành các dịch vụ riêng. Bài tập lớn này thực hành quy trình đó ở quy mô nhỏ, trên một máy cá nhân.

&emsp;&emsp;Nội dung gồm hai phần. Phần thứ nhất dựng Ubuntu trên WSL2, dùng Docker Compose chạy 5 dịch vụ (Nginx, Node-RED, MariaDB, phpMyAdmin, cloudflared), và cho hai website chạy trên hai tên miền riêng qua Nginx và Cloudflare Tunnel. Phần thứ hai xây dựng API REST bằng Node-RED, cấu hình Nginx chuyển tiếp đường dẫn /api/ tới Node-RED để trang web gọi API bằng `fetch()` mà không gặp lỗi CORS hay Mixed Content.

&emsp;&emsp;Về phạm vi, toàn bộ hệ thống chạy trên máy cá nhân nên chỉ truy cập được khi máy đang bật. Dữ liệu API là dữ liệu mẫu. MariaDB và phpMyAdmin đã được dựng nhưng API hiện chưa truy vấn cơ sở dữ liệu (xem mục 3.2).

&emsp;&emsp;Báo cáo gồm ba chương. Chương 1 trình bày cơ sở lý thuyết và các bước dựng hạ tầng đa tên miền. Chương 2 trình bày việc xây dựng API, cấu hình Reverse Proxy và tích hợp vào giao diện web. Chương 3 tổng kết kết quả, ưu nhược điểm và hướng phát triển. Cuối Chương 1 và Chương 2 có mục ghi lại các lỗi gặp phải và cách xử lý.

&emsp;&emsp;Em xin cảm ơn TS. Đỗ Duy Cốp đã giảng dạy và hướng dẫn học phần Phát triển ứng dụng trên nền web. Em cũng cảm ơn Bộ môn Công nghệ thông tin, Khoa Điện tử, Trường Đại học Kỹ thuật Công nghiệp - ĐHTN và các bạn lớp K59KTP.K01 đã hỗ trợ trong quá trình làm bài. Em mong nhận được nhận xét của thầy để hoàn thiện bài tốt hơn.

<div style="page-break-after: always;"></div>

## CHƯƠNG 1. XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN

### 1.1. Cơ sở lý thuyết

#### 1.1.1. Ảo hóa và WSL2

&emsp;&emsp;**Ảo hóa** (virtualization) là kỹ thuật tạo ra nhiều môi trường máy tính độc lập trên cùng một máy vật lý. **WSL2** (Windows Subsystem for Linux 2) chạy một nhân Linux thật bên trong một máy ảo nhẹ do Hyper-V quản lý, nhờ đó có thể dùng Ubuntu ngay trên Windows. Docker Engine cần nhân Linux để chạy container, nên WSL2 là cách đơn giản để dùng Docker trên Windows mà không cần cài máy ảo riêng.

#### 1.1.2. Docker và Docker Compose

&emsp;&emsp;**Docker** đóng gói ứng dụng cùng thư viện và cấu hình vào một container. **Container** là một tiến trình chạy cô lập và dùng chung nhân hệ điều hành với máy chủ, vì vậy khởi động nhanh và nhẹ hơn máy ảo.

<div align="center"><em>Bảng 1.1: Các khái niệm cơ bản trong Docker</em></div>

| Khái niệm | Ý nghĩa |
| :--- | :--- |
| **Image** | Bản mẫu chỉ đọc dùng để tạo container, ví dụ `nginx:alpine` |
| **Container** | Một phiên bản đang chạy của image |
| **Volume** | Nơi lưu dữ liệu bền vững, hoặc ánh xạ thư mục từ máy thật vào container |
| **Network** | Mạng ảo cho phép các container gọi nhau bằng tên dịch vụ |

&emsp;&emsp;**Docker Compose** cho phép mô tả nhiều container trong một tệp `docker-compose.yml` và quản lý chúng bằng một bộ lệnh chung. Các khóa chính trong tệp gồm: `services` (danh sách dịch vụ), `ports` (ánh xạ cổng máy thật:container), `volumes` (ánh xạ dữ liệu), `networks` (mạng nội bộ), `depends_on` (thứ tự khởi động) và `restart` (chính sách tự khởi động lại). Cần lưu ý `depends_on` chỉ quyết định thứ tự khởi động, không đảm bảo dịch vụ phía trước đã sẵn sàng nhận kết nối. Điều này liên quan trực tiếp đến lỗi ở mục 2.3.

<div align="center"><em>Bảng 1.2: Một số lệnh Docker Compose dùng trong bài</em></div>

| Lệnh | Tác dụng |
| :--- | :--- |
| `docker compose up -d` | Tạo và chạy các dịch vụ ở chế độ nền |
| `docker compose ps` | Xem trạng thái các container |
| `docker compose logs <dịch vụ>` | Xem log của một dịch vụ |
| `docker compose down` | Dừng và xóa container, mạng của dự án |

#### 1.1.3. Tên miền và DNS

&emsp;&emsp;**Tên miền** (domain name) là địa chỉ dễ nhớ thay cho địa chỉ IP. Hệ thống **DNS** lưu các bản ghi cho biết một tên miền ứng với địa chỉ nào. Trong bài này, DNS của tên miền ntngoclinh.id.vn do Cloudflare quản lý. Mỗi tên miền hoặc tên miền phụ (ntngoclinh.id.vn, web2.ntngoclinh.id.vn) được trỏ về đường hầm Cloudflare Tunnel bằng bản ghi CNAME, thay vì trỏ về một địa chỉ IP cố định của máy chủ.

&emsp;&emsp;Khi trình duyệt gửi yêu cầu HTTP, tên miền người dùng gõ được đưa vào trường `Host` của yêu cầu. Máy chủ web dựa vào trường này để biết yêu cầu dành cho website nào. Đây là cơ sở của Virtual Host ở mục tiếp theo.

#### 1.1.4. Nginx: web server, Virtual Host và Reverse Proxy

&emsp;&emsp;**Nginx** là web server hiệu năng cao, xử lý yêu cầu theo mô hình sự kiện bất đồng bộ. Hai chức năng được dùng trong bài:

&emsp;&emsp;**Virtual Host** (khối `server`) cho phép một máy chủ phục vụ nhiều website. Nginx so khớp trường `Host` của yêu cầu với chỉ thị `server_name` trong từng khối `server` để chọn khối phù hợp. Nếu không khối nào khớp, Nginx dùng khối mặc định (khối khai báo đầu tiên, hoặc khối có `default_server`). Nhờ cơ chế này, hai tên miền cùng đi vào một cổng 80 vẫn hiển thị hai website khác nhau.

&emsp;&emsp;**Reverse Proxy** là việc Nginx nhận yêu cầu từ client rồi chuyển tiếp (`proxy_pass`) tới một dịch vụ phía sau, ở đây là Node-RED, và trả kết quả về cho client. Client chỉ thấy một địa chỉ duy nhất, dịch vụ nội bộ không phải mở trực tiếp ra Internet.

#### 1.1.5. Cloudflare Tunnel (cloudflared)

&emsp;&emsp;Thông thường, để đưa máy chủ ra Internet cần có IP công khai và mở cổng trên modem. **Cloudflare Tunnel** làm ngược lại: tiến trình `cloudflared` chạy trong máy chủ tự tạo kết nối đi ra (outbound) tới mạng Cloudflare. Khi người dùng truy cập tên miền, Cloudflare chuyển lưu lượng qua kết nối này tới dịch vụ nội bộ.

&emsp;&emsp;Về HTTPS, kết nối mã hóa TLS giữa trình duyệt và Cloudflare do Cloudflare đảm nhận. Đoạn từ `cloudflared` tới Nginx đi qua mạng Docker nội bộ bằng HTTP thường. Vì vậy Nginx trong bài chỉ cần lắng nghe cổng 80 mà không cần cấu hình chứng chỉ.

&emsp;&emsp;Ưu điểm của cách này là không cần mở cổng, không cần IP tĩnh và có HTTPS tự động. Hạn chế là hệ thống phụ thuộc vào dịch vụ Cloudflare và vào việc máy chủ đang bật.

#### 1.1.6. MariaDB và phpMyAdmin

&emsp;&emsp;**MariaDB** là hệ quản trị cơ sở dữ liệu quan hệ, tương thích với MySQL. **phpMyAdmin** là ứng dụng web để quản trị MariaDB/MySQL qua giao diện đồ họa, thay cho việc gõ lệnh SQL. Trong bài, MariaDB tự chạy tệp `init.sql` ở lần khởi động đầu để tạo bảng và dữ liệu mẫu, còn phpMyAdmin dùng để kiểm tra kết quả.

#### 1.1.7. Sơ đồ kiến trúc hệ thống

```text
Người dùng (Internet)
        | HTTPS
        v
[ Cloudflare ]  ntngoclinh.id.vn / web2.ntngoclinh.id.vn
        | Tunnel (kết nối outbound từ cloudflared)
        v
[ cloudflared ] ---> [ nginx :80 ] --+--> /usr/share/nginx/html/web1
                                     +--> /usr/share/nginx/html/web2
                                     +--> /api/ --> [ nodered :1880 ]

[ phpmyadmin :8081 ] ---------------------------> [ mariadb :3306 ]
(tất cả chạy trong mạng Docker app_network)
```
<div align="center"><em>Hình 1.1: Sơ đồ kiến trúc tổng thể hệ thống</em></div>

&emsp;&emsp;Trong sơ đồ này Node-RED chưa kết nối với MariaDB vì API hiện dùng dữ liệu mẫu (xem mục 3.2).

### 1.2. Các bước thực hiện

#### 1.2.1. Chuẩn bị môi trường Linux trên WSL2

&emsp;&emsp;Hệ thống dùng Ubuntu chạy trên WSL2 để mô phỏng môi trường máy chủ Linux và tránh cài trực tiếp các phần mềm lên Windows 11. Cài đặt từ PowerShell (quyền Administrator) và kiểm tra phiên bản WSL:

```powershell
wsl --install -d Ubuntu
wsl -l -v
```

&emsp;&emsp;Cột VERSION của Ubuntu phải là 2. Cấu trúc thư mục của dự án:

```text
BTL_Web_NguyenThiNgocLinh/
├── docker-compose.yml   # Điều phối 5 dịch vụ
├── .env.example         # Mẫu biến môi trường (token Cloudflare)
├── .gitignore           # Loại trừ .env và tệp tạm
├── nginx/
│   └── nginx.conf       # Virtual Host và Reverse Proxy
├── nodered/
│   └── flows.json       # Các luồng API của Node-RED
├── mariadb/
│   └── init.sql         # Tạo bảng và dữ liệu mẫu
├── html/
│   ├── web1/            # Website 1 (index.html, app.js)
│   └── web2/            # Website 2 (index.html)
├── images/              # Ảnh chụp minh chứng
└── README.md
```

#### 1.2.2. Cài đặt Docker Engine và Docker Compose

&emsp;&emsp;Cài từ kho APT chính thức của Docker trên Ubuntu:

```bash
# 1. Cập nhật hệ thống và cài các gói phụ thuộc
sudo apt update
sudo apt install -y ca-certificates curl gnupg

# 2. Thêm khóa GPG của Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# 3. Thêm kho Docker vào nguồn APT
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 4. Cài Docker Engine, CLI, containerd, buildx và plugin Compose
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin

# 5. Cho phép dùng docker không cần sudo, rồi đăng nhập lại shell
sudo usermod -aG docker $USER
```

&emsp;&emsp;Sau khi cài đặt, kiểm tra lại phiên bản bằng lệnh `docker --version` và `docker compose version`.

#### 1.2.3. Triển khai 5 dịch vụ bằng Docker Compose

&emsp;&emsp;Tệp `docker-compose.yml` khai báo 5 dịch vụ chạy chung trong mạng nội bộ `app_network` (driver bridge). Bảng 1.3 tóm tắt vai trò từng dịch vụ.

<div align="center"><em>Bảng 1.3: Năm dịch vụ trong docker-compose.yml</em></div>

| Dịch vụ | Container | Image | Cổng mở ra máy thật | Vai trò |
| :--- | :--- | :--- | :--- | :--- |
| `nginx` | `my_nginx` | `nginx:alpine` | 80 | Web server, Virtual Host, Reverse Proxy |
| `nodered` | `backend_nodered` | `nodered/node-red:latest` | 1880 | Backend API |
| `mariadb` | `database_mariadb` | `mariadb:latest` | Không mở (chỉ cổng 3306 nội bộ) | Cơ sở dữ liệu |
| `phpmyadmin` | `admin_phpmyadmin` | `phpmyadmin:latest` | 8081 | Quản trị cơ sở dữ liệu |
| `cloudflared` | `tunnel_cloudflared` | `cloudflare/cloudflared:latest` | Không mở | Đường hầm ra Internet |

&emsp;&emsp;Nội dung tệp `docker-compose.yml`:

```yaml
services:
  nginx:
    image: nginx:alpine
    container_name: my_nginx
    restart: always
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./html:/usr/share/nginx/html:ro
    depends_on:
      - nodered
      - mariadb
    networks:
      - app_network

  nodered:
    image: nodered/node-red:latest
    container_name: backend_nodered
    restart: always
    ports:
      - "1880:1880"
    volumes:
      - ./nodered:/data
    depends_on:
      - mariadb
    networks:
      - app_network

  mariadb:
    image: mariadb:latest
    container_name: database_mariadb
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: my_app
      MYSQL_USER: app_user
      MYSQL_PASSWORD: app_password
    volumes:
      - mariadb_data:/var/lib/mysql
      - ./mariadb/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - app_network

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: admin_phpmyadmin
    restart: always
    ports:
      - "8081:80"
    environment:
      PMA_HOST: mariadb
      PMA_PORT: 3306
      MYSQL_ROOT_PASSWORD: rootpassword
    depends_on:
      - mariadb
    networks:
      - app_network

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: tunnel_cloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate run --url http://my_nginx:80 --token ${CLOUDFLARE_TUNNEL_TOKEN}
    networks:
      - app_network

volumes:
  mariadb_data:
    driver: local

networks:
  app_network:
    driver: bridge
```

&emsp;&emsp;Một số điểm cần chú ý trong cấu hình:

- Cổng 80:80 nghĩa là cổng 80 của máy thật chuyển vào cổng 80 của container. Hậu tố `:ro` ở các volume của Nginx là chỉ đọc, tránh container ghi đè lên mã nguồn.
- Các container gọi nhau bằng tên dịch vụ hoặc tên container nhờ DNS nội bộ của mạng Docker (ví dụ Nginx gọi `nodered`, `cloudflared` gọi `my_nginx`).
- Dữ liệu MariaDB nằm trong volume `mariadb_data` nên không mất khi container bị xóa. Tệp `init.sql` chỉ được chạy khi volume còn trống.
- Biến `CLOUDFLARE_TUNNEL_TOKEN` được đọc từ tệp `.env` (sao chép từ `.env.example`), không ghi trực tiếp vào tệp Compose để tránh lộ token khi đẩy lên GitHub.
- Mật khẩu cơ sở dữ liệu trong tệp này chỉ là giá trị thử nghiệm (xem hạn chế ở mục 3.2).

&emsp;&emsp;Khởi chạy và kiểm tra:

```bash
cp .env.example .env     # điền CLOUDFLARE_TUNNEL_TOKEN vào tệp .env
docker compose up -d
docker compose ps
```

![Trạng thái 5 container sau khi chạy docker compose up -d](./images/01_wsl_docker_ps.png)
<div align="center"><em>Hình 1.2: Trạng thái 5 container sau khi chạy <code>docker compose up -d</code></em></div>

#### 1.2.4. Cấu hình Nginx cho hai website trên hai tên miền

&emsp;&emsp;Trong `nginx/nginx.conf` khai báo hai khối `server` cùng lắng nghe cổng 80 và phân biệt bằng `server_name`. Website 1 (ntngoclinh.id.vn) có thư mục gốc `/usr/share/nginx/html/web1`, Website 2 (web2.ntngoclinh.id.vn) có thư mục gốc `/usr/share/nginx/html/web2`.

```nginx
# Website 1
server {
    listen 80;
    server_name ntngoclinh.id.vn localhost "";

    location / {
        root /usr/share/nginx/html/web1;
        index index.html index.htm;
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        resolver 127.0.0.11 valid=10s;
        set $nodered_url "http://nodered:1880";
        proxy_pass $nodered_url;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# Website 2
server {
    listen 80;
    server_name web2.ntngoclinh.id.vn web2.localhost;

    location / {
        root /usr/share/nginx/html/web2;
        index index.html index.htm;
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        resolver 127.0.0.11 valid=10s;
        set $nodered_url "http://nodered:1880";
        proxy_pass $nodered_url;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

&emsp;&emsp;Giải thích các chỉ thị chính:

- `server_name` quyết định khối nào xử lý yêu cầu, dựa trên trường `Host`. Giá trị `localhost` và `web2.localhost` dùng để thử trên máy cục bộ. Giá trị rỗng `""` khiến khối này nhận cả các yêu cầu không có `Host`, và vì là khối khai báo đầu tiên nên Website 1 cũng là website mặc định khi không khớp tên nào.
- `root` và `index` chỉ thư mục chứa mã nguồn và tệp mở đầu. `try_files` thử lần lượt tệp đúng với đường dẫn, rồi thư mục, cuối cùng trả về `index.html`.
- Khối `location /api/` chuyển các yêu cầu API sang Node-RED. Phần này giải thích ở mục 2.2.2.

&emsp;&emsp;Kiểm tra cú pháp và Virtual Host ngay trên máy chủ bằng cách gửi cùng một địa chỉ nhưng khác trường `Host`:

```bash
docker exec my_nginx nginx -t
curl -s -H "Host: ntngoclinh.id.vn" http://localhost/ | grep -i "<title>"
curl -s -H "Host: web2.ntngoclinh.id.vn" http://localhost/ | grep -i "<title>"
```

Kết quả:

```text
    <title>Hệ Thống Hạ Tầng & Dịch Vụ Web Hiện Đại</title>
    <title>Website 2 - Virtual Host Isolation</title>
```

&emsp;&emsp;Hai lệnh `curl` cùng gửi tới localhost:80 nhưng trả về hai trang có tiêu đề khác nhau, chứng tỏ Nginx chọn website theo trường `Host`.

#### 1.2.5. Kết nối tên miền thật qua Cloudflare Tunnel

&emsp;&emsp;Các bước thực hiện:

1. Tên miền ntngoclinh.id.vn được chuyển nameserver sang Cloudflare để Cloudflare quản lý DNS.
2. Trong Cloudflare Zero Trust, vào mục Tunnels, tạo tunnel loại `cloudflared` tên baitaptonghop và sao chép token vào biến `CLOUDFLARE_TUNNEL_TOKEN` trong tệp `.env`.
3. Thêm hai public hostname là ntngoclinh.id.vn và web2.ntngoclinh.id.vn, cả hai trỏ tới dịch vụ http://my_nginx:80. Cloudflare tự tạo bản ghi CNAME tương ứng.
4. Chạy `docker compose up -d`. Khi container `tunnel_cloudflared` kết nối thành công, tunnel chuyển sang trạng thái Healthy.

![Cloudflare Tunnel baitaptonghop ở trạng thái Healthy với 2 tên miền](./images/02_cloudflare_tunnel.png)
<div align="center"><em>Hình 1.3: Cloudflare Tunnel baitaptonghop ở trạng thái Healthy với 2 tên miền</em></div>

&emsp;&emsp;Sau khi tunnel hoạt động, hai website truy cập được qua Internet bằng HTTPS do Cloudflare cấp:

![Website 1 chạy trên tên miền ntngoclinh.id.vn](./images/03_web1_domain.png)
<div align="center"><em>Hình 1.4: Website 1 chạy trên tên miền ntngoclinh.id.vn</em></div>

![Website 2 chạy độc lập trên tên miền web2.ntngoclinh.id.vn](./images/05_web2_domain.png)
<div align="center"><em>Hình 1.5: Website 2 chạy độc lập trên tên miền web2.ntngoclinh.id.vn</em></div>

### 1.3. Lỗi gặp phải và cách xử lý (Bài tập 1)

&emsp;&emsp;Trong quá trình triển khai đã gặp ba lỗi sau.

**Lỗi 1: Xung đột cổng**
- Thông báo lỗi: `Bind for 0.0.0.0:8081 failed: port is already allocated`.
- Nguyên nhân: các container của bài thực hành trước được đặt `restart: always` nên tự chạy lại khi WSL2 khởi động, chiếm các cổng 80, 1880 và 8081.
- Cách khắc phục: dùng `docker ps` để xem container nào đang giữ cổng, rồi dừng đúng dự án cũ bằng `docker compose down` trong thư mục của dự án đó. Trong bài này đã dừng toàn bộ container cũ bằng `docker stop $(docker ps -q)`. Lệnh này dừng mọi container trên máy nên chỉ nên dùng khi không có container nào khác cần giữ.

**Lỗi 2: 404 Not Found do sai đường dẫn mount**
- Nguyên nhân: ở lần cấu hình đầu, hai thư mục `web1/` và `web2/` nằm ngang hàng với `docker-compose.yml`, nhưng volume lại khai báo `./html:/usr/share/nginx/html`. Thư mục `./html` chưa tồn tại nên Docker tạo ra một thư mục rỗng và mount vào container, làm Nginx không thấy tệp nào.
- Cách khắc phục: đưa `web1/` và `web2/` vào bên trong `./html/` để đường dẫn trên máy thật khớp với khai báo volume.

**Lỗi 3: Cloudflare trả về HTTP 503 (No ingress rules were defined)**
- Nguyên nhân: thông báo này xuất hiện khi container `tunnel_cloudflared` đã kết nối thành công nhưng trên bảng điều khiển Cloudflare Zero Trust chưa có quy tắc định tuyến (Public Hostname) nào cho tên miền đang truy cập. Khi chạy với `--token`, `cloudflared` lấy bảng định tuyến từ xa trên Cloudflare (tham số `--url http://my_nginx:80` trong `docker-compose.yml` được giữ lại từ cấu hình ban đầu nhưng không thay thế cho khai báo Public Hostname).
- Cách khắc phục: vào bảng điều khiển Cloudflare Zero Trust, khai báo đầy đủ hai Public Hostname (`ntngoclinh.id.vn` và `web2.ntngoclinh.id.vn`) cùng trỏ tới dịch vụ `http://my_nginx:80`.

<div style="page-break-after: always;"></div>

## CHƯƠNG 2. XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API

### 2.1. Cơ sở lý thuyết

#### 2.1.1. RESTful API và các phương thức HTTP

&emsp;&emsp;**API** (Application Programming Interface) là giao diện để các phần mềm trao đổi dữ liệu với nhau. **REST** là phong cách thiết kế API dựa trên HTTP, trong đó mỗi tài nguyên có một URL và được thao tác bằng các phương thức chuẩn.

<div align="center"><em>Bảng 2.1: Phương thức HTTP sử dụng trong bài</em></div>

| Phương thức | Mục đích | Ví dụ trong bài |
| :--- | :--- | :--- |
| **GET** | Lấy dữ liệu, không thay đổi dữ liệu trên máy chủ | `GET /api/tacke` |
| **POST** | Gửi dữ liệu lên máy chủ để xử lý | `POST /api/login`, `POST /api/check_logined`, `POST /api/mat` |

<div align="center"><em>Bảng 2.2: Mã trạng thái HTTP thường gặp</em></div>

| Mã | Ý nghĩa |
| :--- | :--- |
| 200 | Thành công |
| 401 | Chưa xác thực hoặc xác thực sai |
| 404 | Không tìm thấy tài nguyên |
| 502 | Cổng proxy không nhận được phản hồi hợp lệ từ dịch vụ phía sau |
| 503 | Dịch vụ chưa sẵn sàng |

#### 2.1.2. Định dạng dữ liệu JSON

&emsp;&emsp;**JSON** (JavaScript Object Notation) là định dạng văn bản gồm các cặp khóa/giá trị, mảng và đối tượng lồng nhau, được hầu hết ngôn ngữ lập trình và trình duyệt hỗ trợ. API `/api/tacke` trong bài trả về JSON gồm các trường `ok` (1 là thành công), `msg` (thông báo), `system`, `author`, `timestamp` và `dssv` (mảng danh sách thành viên, mỗi phần tử có `name` và `money`).

#### 2.1.3. Node-RED và lập trình theo luồng

&emsp;&emsp;**Node-RED** là công cụ lập trình trực quan chạy trên Node.js. Mỗi chức năng là một node, các node nối với nhau bằng dây để tạo thành một flow. Bài dùng ba loại node:

<div align="center"><em>Bảng 2.3: Vai trò các node Node-RED sử dụng</em></div>

| Node | Vai trò |
| :--- | :--- |
| `http in` | Mở một endpoint, nhận yêu cầu từ client |
| `function` | Chạy mã JavaScript xử lý dữ liệu trong `msg.payload` |
| `http response` | Gửi kết quả về cho client |

#### 2.1.4. Cookie và phiên đăng nhập

&emsp;&emsp;HTTP không lưu trạng thái, nghĩa là mỗi yêu cầu độc lập với yêu cầu trước. Để duy trì trạng thái đăng nhập giữa các lần tải trang, máy chủ sau khi kiểm tra tài khoản sẽ cấp một chuỗi token phiên (session token). Theo chuẩn bảo mật, token thường được cấp qua tiêu đề HTTP `Set-Cookie` với các thuộc tính `HttpOnly`, `Secure` và `SameSite`. Trong phạm vi bài thực hành này, để đơn giản hóa luồng xử lý trên Node-RED và dễ quan sát bằng JavaScript, API trả về token `ck` trong thân JSON; phía trình duyệt lưu giá trị này vào `document.cookie` (`session_token`) và gửi lại trong phần thân JSON ở các yêu cầu tiếp theo.

#### 2.1.5. Same-Origin Policy, CORS và Mixed Content

&emsp;&emsp;Origin của một trang gồm ba phần: giao thức, tên miền và cổng. **Same-Origin Policy** chỉ cho JavaScript của trang đọc phản hồi từ cùng origin.

&emsp;&emsp;**CORS** (Cross-Origin Resource Sharing) là cơ chế cho phép nới quy tắc trên khi máy chủ khai báo rõ, thường bằng tiêu đề `Access-Control-Allow-Origin`. Nếu máy chủ không cho phép, trình duyệt không cho JavaScript đọc phản hồi của yêu cầu khác origin.

&emsp;&emsp;**Mixed Content** xảy ra khi một trang HTTPS tải tài nguyên bằng HTTP. Trình duyệt chặn các yêu cầu này vì chúng làm giảm tính an toàn của cả trang.

&emsp;&emsp;Có thêm một lý do nữa không nên gọi thẳng cổng 1880: địa chỉ localhost trong mã JavaScript chạy ở trình duyệt chỉ vào máy của người đang xem, không phải máy chủ.

&emsp;&emsp;Cách giải quyết trong bài là dùng Nginx Reverse Proxy để API nằm dưới cùng tên miền với giao diện. Trình duyệt chỉ gọi đường dẫn tương đối `/api/...`, cùng origin và cùng giao thức HTTPS, nên không phát sinh CORS lẫn Mixed Content.

#### 2.1.6. Fetch API và xử lý bất đồng bộ

&emsp;&emsp;**Fetch API** là chuẩn của trình duyệt để gửi yêu cầu HTTP từ JavaScript và trả về Promise. Kết hợp với `async/await`, mã bất đồng bộ viết gọn như mã tuần tự: `await fetch(url)` để gửi yêu cầu, `await response.json()` để đọc dữ liệu, sau đó cập nhật giao diện (DOM). Trong thực tế nên kiểm tra thêm `response.ok` vì `fetch()` chỉ ném ngoại lệ khi lỗi mạng chứ không tự báo lỗi với các mã trạng thái 404 hay 500.

### 2.2. Các bước thực hiện

#### 2.2.1. Xây dựng Backend API trên Node-RED

&emsp;&emsp;Giao diện thiết kế Node-RED truy cập tại http://localhost:1880. Mỗi endpoint là một flow gồm ba node nối tiếp: `http in`, `function`, `http response`. API gồm bốn endpoint mô tả ở Bảng 2.4.

<div align="center"><em>Bảng 2.4: Danh sách endpoint của API</em></div>

| Endpoint | Phương thức | Dữ liệu gửi lên | Phản hồi chính | Chức năng |
| :--- | :--- | :--- | :--- | :--- |
| `/api/tacke` | GET | Không có | JSON chứa `ok`, `msg`, `dssv` | Trả về thông tin sinh viên và danh sách `dssv` |
| `/api/login` | POST | JSON `{ "uid", "pwd" }` | JSON chứa `ok`, `fullname`, `ck` | Kiểm tra tài khoản mẫu, cấp token phiên `ck` |
| `/api/check_logined` | POST | JSON `{ "ck" }` | JSON `{ "ok": 1/0, "msg" }` | Kiểm tra chuỗi `ck` có hợp lệ không |
| `/api/mat` | POST | JSON `{ "ck" }` | JSON chứa `ok`, `data` (bảng điểm) | Trả về dữ liệu mật khi `ck` hợp lệ |

&emsp;&emsp;Trích đoạn mã trong node `function` của `GET /api/tacke` (`nodered/flows.json`). Dữ liệu là dữ liệu mẫu, gán cứng trong mã:

```javascript
msg.payload = {
  "ok": 1,
  "msg": "Truy vấn API thành công!",
  "system": "Enterprise Web Infrastructure - K59KMT",
  "author": "Nguyễn Thị Ngọc Linh",
  "timestamp": new Date().toISOString(),
  "dssv": [
    {"name": "Nguyễn Thị Ngọc Linh", "money": 999},
    {"name": "TS. Đỗ Duy Cốp", "money": 123},
    {"name": "David", "money": 456},
    {"name": "Minh Anh", "money": 650},
    {"name": "Hoàng Nam", "money": 820}
  ]
};
return msg;
```

![Các luồng API trong Node-RED](./images/06_nodered_flow.png)
<div align="center"><em>Hình 2.1: Các luồng API trong Node-RED (localhost:1880)</em></div>

#### 2.2.2. Chuyển tiếp API qua Nginx Reverse Proxy

&emsp;&emsp;Nếu trang web trên https://ntngoclinh.id.vn gọi thẳng http://localhost:1880/api/tacke thì gặp cả ba vấn đề đã nêu ở mục 2.1.5: khác origin, trang HTTPS gọi HTTP, và localhost là máy của người xem. Do đó Nginx được cấu hình chuyển tiếp đường dẫn `/api/` tới Node-RED:

```nginx
location /api/ {
    resolver 127.0.0.11 valid=10s;
    set $nodered_url "http://nodered:1880";
    proxy_pass $nodered_url;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

&emsp;&emsp;Luồng đi của một yêu cầu API:

```text
Trình duyệt --HTTPS--> Cloudflare --Tunnel--> cloudflared --HTTP--> nginx:80
   GET /api/tacke                                               |
                                                  location /api/ (proxy_pass)
                                                                v
                                                         nodered:1880
```

&emsp;&emsp;Ý nghĩa các chỉ thị:

- `resolver 127.0.0.11` là DNS nội bộ của Docker, dùng để tìm địa chỉ của container `nodered`.
- `set $nodered_url ...; proxy_pass $nodered_url;` đưa địa chỉ đích vào biến. Khi `proxy_pass` có biến, Nginx chỉ phân giải tên `nodered` lúc có yêu cầu thực tế chứ không phải lúc khởi động (lý do ở mục 2.3). Vì `proxy_pass` không kèm đường dẫn, Nginx giữ nguyên URI gốc, nên `/api/tacke` được chuyển tới Node-RED đúng là `/api/tacke`.
- `proxy_set_header` giữ lại thông tin gốc của yêu cầu (`Host`, địa chỉ IP client, giao thức) để Node-RED biết.

&emsp;&emsp;Lưu ý: HTTPS kết thúc tại Cloudflare, còn Nginx chỉ lắng nghe cổng 80 như đã nêu ở mục 1.1.5.

#### 2.2.3. Tích hợp Frontend gọi API

&emsp;&emsp;Website 1 (`html/web1/index.html` và `html/web1/app.js`) dùng `fetch()` với `async/await` để gọi `/api/tacke`, nhận JSON, hiển thị danh sách, cho phép lọc theo tên và tự tính tổng số tiền.

```javascript
async function fetchApiData() {
    const statusDiv = document.getElementById('statusMessage');
    const searchContainer = document.getElementById('searchContainer');
    const statsRow = document.getElementById('statsRow');

    statusDiv.innerHTML = '<span class="text-primary"><i class="fa-solid fa-spinner fa-spin me-1"></i>Đang tải dữ liệu từ API Node-RED...</span>';

    try {
        const response = await fetch('/api/tacke');
        if (!response.ok) {
            throw new Error('HTTP ' + response.status);
        }
        const data = await response.json();

        if (data.ok === 1 && Array.isArray(data.dssv)) {
            statusDiv.innerHTML = `<span class="text-success"><i class="fa-solid fa-check me-1"></i>Truy vấn thành công! Hệ thống: ${data.system}</span>`;
            searchContainer.classList.remove('d-none');
            statsRow.classList.remove('d-none');
            studentsData = data.dssv;
            renderStudents(studentsData);
        } else {
            statusDiv.innerHTML = '<span class="text-danger">Không nhận được định dạng dữ liệu hợp lệ!</span>';
        }
    } catch (err) {
        statusDiv.innerHTML = '<span class="text-danger"><i class="fa-solid fa-triangle-exclamation me-1"></i>Lỗi kết nối tới Reverse Proxy /api/tacke</span>';
    }
}
```

&emsp;&emsp;Quy trình của hàm: hiển thị trạng thái đang tải, gửi yêu cầu tới đường dẫn tương đối `/api/tacke`, đọc JSON, kiểm tra trường `ok` và kiểu mảng của `dssv`, sau đó hiển thị thanh tìm kiếm, thống kê và danh sách thành viên.

&emsp;&emsp;Kết quả khi bấm nút "Lấy Dữ Liệu API (/api/tacke)" trên https://ntngoclinh.id.vn: hiển thị 5 thành viên và tổng quỹ 3.048 VNĐ (999 + 123 + 456 + 650 + 820), kèm ô tìm kiếm theo tên.

![Website 1 hiển thị dữ liệu từ API /api/tacke qua tên miền thật](./images/04_web1_api.png)
<div align="center"><em>Hình 2.2: Website 1 hiển thị dữ liệu từ API /api/tacke qua tên miền thật</em></div>

#### 2.2.4. Kiểm thử API và phiên đăng nhập

&emsp;&emsp;Kiểm thử nhanh API qua Nginx bằng `curl` mà không cần mở trình duyệt:

```bash
# 1. Kiểm thử GET /api/tacke
curl -i -H "Host: ntngoclinh.id.vn" http://localhost/api/tacke
```

Kết quả:

```text
HTTP/1.1 200 OK
Server: nginx/1.31.6
Date: Thu, 03 Dec 2026 07:28:41 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 369
Connection: keep-alive
ETag: W/"171-K41sz71MVwLyihrY1W+RHccwU0s"

{"ok":1,"msg":"Truy vấn API thành công!","system":"Enterprise Web Infrastructure - K59KMT","author":"Nguyễn Thị Ngọc Linh","timestamp":"2026-12-03T07:28:41.357Z","dssv":[{"name":"Nguyễn Thị Ngọc Linh","money":999},{"name":"TS. Đỗ Duy Cốp","money":123},{"name":"David","money":456},{"name":"Minh Anh","money":650},{"name":"Hoàng Nam","money":820}]}
```

```bash
# 2. Kiểm thử đăng nhập POST /api/login (nhận token ck trong JSON)
curl -i -X POST http://localhost/api/login \
  -H "Host: ntngoclinh.id.vn" -H "Content-Type: application/json" \
  -d '{"uid":"ngoclinh","pwd":"123456"}'
```

Kết quả:

```text
HTTP/1.1 200 OK
Server: nginx/1.31.6
Date: Thu, 03 Dec 2026 07:30:53 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 140
Connection: keep-alive
ETag: W/"8c-jrbm9ZSlN7LikVNO/xzb6vfYT+U"

{"ok":1,"msg":"Đăng nhập thành công!","uid":"ngoclinh","fullname":"Nguyễn Thị Ngọc Linh","ck":"session_ekx3qduf491796283053014"}
```

```bash
# 3. Kiểm thử xác thực phiên với token ck vừa nhận
curl -i -X POST http://localhost/api/check_logined \
  -H "Host: ntngoclinh.id.vn" -H "Content-Type: application/json" \
  -d '{"ck":"session_ekx3qduf491796283053014"}'
```

Kết quả:

```text
HTTP/1.1 200 OK
Server: nginx/1.31.6
Date: Thu, 03 Dec 2026 07:30:53 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 49
Connection: keep-alive
ETag: W/"31-bKGxw9E3/FakkM2WOz24Q82sDw8"

{"ok":1,"msg":"Phiên đăng nhập hợp lệ!"}
```

### 2.3. Lỗi gặp phải và cách xử lý (Bài tập 2)

**Lỗi: `nginx: [emerg] host not found in upstream "nodered"`**
- Hiện tượng: container Nginx liên tục ở trạng thái Restarting. Xem nguyên nhân bằng `docker logs my_nginx`.
- Nguyên nhân: khi viết cứng `proxy_pass http://nodered:1880/api/;`, Nginx phân giải tên `nodered` ngay lúc khởi động. Nếu container `nodered` khởi động chậm hơn và chưa có trong DNS nội bộ của Docker, Nginx báo lỗi rồi thoát, sau đó `restart: always` khởi động lại và lặp lại lỗi. Cấu hình `depends_on` không giúp được vì nó chỉ đảm bảo thứ tự khởi động, không đảm bảo Node-RED đã sẵn sàng.
- Cách khắc phục: dùng `resolver 127.0.0.11 valid=10s;` kết hợp gán địa chỉ đích vào biến (`set $nodered_url "http://nodered:1880"; proxy_pass $nodered_url;`). Khi đó Nginx chỉ phân giải tên khi có yêu cầu thực tế, nên không còn thoát lúc khởi động. Sau khi sửa, Nginx khởi động ổn định trong các lần chạy thử.

<div style="page-break-after: always;"></div>

## CHƯƠNG 3. TỔNG KẾT

### 3.1. Kết quả đạt được

&emsp;&emsp;Bài tập lớn đã hoàn thành các nội dung chính của đề bài:

- Dựng môi trường Ubuntu trên WSL2, cài Docker Engine và Docker Compose.
- Chạy 5 dịch vụ bằng một tệp `docker-compose.yml`: `nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`.
- Cấu hình Nginx chạy hai website độc lập trên hai tên miền thật ntngoclinh.id.vn và web2.ntngoclinh.id.vn, đưa ra Internet qua Cloudflare Tunnel với HTTPS tự động.
- Xây dựng API REST bằng Node-RED, chuyển tiếp qua Nginx Reverse Proxy và gọi bằng `fetch()` từ giao diện, không phát sinh lỗi CORS hay Mixed Content.
- Đưa mã nguồn, tệp cấu hình, báo cáo và ảnh minh chứng lên GitHub công khai.

### 3.2. Ưu điểm và hạn chế

<div align="center"><em>Bảng 3.1: Đánh giá ưu điểm và hạn chế của hệ thống</em></div>

| Nội dung | Chi tiết |
| :--- | :--- |
| **Ưu điểm** | Toàn bộ hệ thống khởi chạy bằng một lệnh `docker compose up -d`, dễ sao chép sang máy khác. Không cần mở cổng hay IP tĩnh nhờ Cloudflare Tunnel. Hai website và API dùng chung một điểm vào là Nginx nên gọn và dễ kiểm soát. |
| **Hạn chế** | API dùng dữ liệu gán cứng trong node `function`, chưa truy vấn MariaDB, nên MariaDB và phpMyAdmin hiện chưa phục vụ chức năng nào của ứng dụng. Mật khẩu cơ sở dữ liệu viết trực tiếp trong `docker-compose.yml`. Cơ chế đăng nhập ở mức minh họa (chưa băm mật khẩu, lưu token `ck` bằng `document.cookie` phía client thay vì `Set-Cookie HttpOnly`, chưa kiểm tra phiên với cơ sở dữ liệu). Các cổng 80, 1880 và 8081 đang mở trên máy chủ, trong đó 1880 và 8081 là cổng quản trị chưa có xác thực. Image dùng thẻ `latest` nên phiên bản có thể thay đổi giữa các lần chạy. Hệ thống chỉ hoạt động khi máy cá nhân đang bật. |

### 3.3. Hướng phát triển

- Kết nối Node-RED với MariaDB để truy vấn dữ liệu thật thay cho dữ liệu gán cứng.
- Chuyển mật khẩu và khóa vào tệp `.env`, bật xác thực cho Node-RED và phpMyAdmin hoặc chỉ cho truy cập nội bộ (ví dụ mở cổng dạng `127.0.0.1:8081:80`).
- Cố định phiên bản image thay cho `latest`.
- Băm mật khẩu, cấp phiên đăng nhập qua `Set-Cookie` (`HttpOnly`, `Secure`) và đặt thời hạn hết hạn cho phiên.
- Triển khai lên máy chủ đám mây (VPS) để hệ thống chạy liên tục, không phụ thuộc máy cá nhân.

### 3.4. Kiến thức và kỹ năng rút ra

&emsp;&emsp;Qua bài tập lớn, em nắm được cách đóng gói và điều phối nhiều dịch vụ bằng Docker Compose; cơ chế Virtual Host của Nginx dựa trên trường `Host` của HTTP; cách Reverse Proxy giải quyết CORS và Mixed Content bằng việc đưa giao diện và API về cùng một origin; cách đưa hệ thống nội bộ ra Internet bằng Cloudflare Tunnel mà không mở cổng; cách xây dựng API bằng Node-RED và gọi API bằng `fetch()`. Về kỹ năng, bài rèn việc đọc log container (`docker logs`) để tìm nguyên nhân lỗi và kiểm thử từng lớp (Nginx, API, giao diện) bằng `curl` trước khi kiểm thử trên trình duyệt.

<div style="page-break-after: always;"></div>

## TÀI LIỆU THAM KHẢO

1. Docker Inc., "Docker Compose overview", https://docs.docker.com/compose/, truy cập tháng 12/2026.
2. Docker Inc., "Install Docker Engine on Ubuntu", https://docs.docker.com/engine/install/ubuntu/, truy cập tháng 12/2026.
3. Microsoft, "Windows Subsystem for Linux Documentation", https://learn.microsoft.com/windows/wsl/, truy cập tháng 12/2026.
4. Nginx, "How nginx processes a request", https://nginx.org/en/docs/http/request_processing.html, truy cập tháng 12/2026.
5. Nginx, "Module ngx_http_proxy_module", https://nginx.org/en/docs/http/ngx_http_proxy_module.html, truy cập tháng 12/2026.
6. Cloudflare, "Cloudflare Tunnel", https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/, truy cập tháng 12/2026.
7. Node-RED, "Documentation", https://nodered.org/docs/, truy cập tháng 12/2026.
8. MDN Web Docs, "Cross-Origin Resource Sharing (CORS)", https://developer.mozilla.org/docs/Web/HTTP/CORS, truy cập tháng 12/2026.
9. MDN Web Docs, "Mixed content", https://developer.mozilla.org/docs/Web/Security/Mixed_content, truy cập tháng 12/2026.
10. MDN Web Docs, "Using the Fetch API", https://developer.mozilla.org/docs/Web/API/Fetch_API/Using_Fetch, truy cập tháng 12/2026.
