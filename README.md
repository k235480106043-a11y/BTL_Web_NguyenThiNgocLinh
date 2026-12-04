<div align="center" style="padding-top: 20px;">

<h2 style="font-size: 21px; margin: 4px 0; border: none;">TRƯỜNG ĐẠI HỌC KỸ THUẬT CÔNG NGHIỆP THÁI NGUYÊN</h2>
<h3 style="font-size: 19px; margin: 4px 0; border: none;">KHOA ĐIỆN TỬ</h3>
<h4 style="font-size: 17px; margin: 4px 0; border: none;">BỘ MÔN: CÔNG NGHỆ THÔNG TIN</h4>
<p style="font-size: 16px; margin: 8px 0;">----------- 📖 -----------</p>

<br>

<img src="./images/logo_tnut.png" width="175" alt="Logo Trường Đại học Kỹ thuật Công nghiệp Thái Nguyên">

<br><br>

<h1 style="font-size: 40px; margin: 12px 0 6px 0; border: none;">BÀI TẬP LỚN</h1>
<h2 style="font-size: 25px; margin: 0 0 12px 0; border: none;">PHÁT TRIỂN ỨNG DỤNG TRÊN NỀN WEB</h2>

<br>

<h3 style="font-size: 21px; margin: 6px 0; border: none;">ĐỀ TÀI:</h3>
<h2 style="font-size: 23px; margin: 4px 0; border: none; line-height: 1.45;">TRIỂN KHAI HẠ TẦNG WEB ĐA TÊN MIỀN<br>VÀ DỊCH VỤ API VỚI DOCKER</h2>

<br><br>

<table style="font-size: 18px; margin: 0 auto; border-collapse: collapse; border: none;">
  <tr>
    <td align="left" style="border: none; padding: 6px 12px;"><strong>GIÁO VIÊN HƯỚNG DẪN</strong></td>
    <td align="center" style="border: none; padding: 6px 8px;"><strong>:</strong></td>
    <td align="left" style="border: none; padding: 6px 12px;"><strong>ThS. ĐỖ DUY CỐP</strong></td>
  </tr>
  <tr>
    <td align="left" style="border: none; padding: 6px 12px;"><strong>SINH VIÊN THỰC HIỆN</strong></td>
    <td align="center" style="border: none; padding: 6px 8px;"><strong>:</strong></td>
    <td align="left" style="border: none; padding: 6px 12px;"><strong>NGUYỄN THỊ NGỌC LINH</strong></td>
  </tr>
  <tr>
    <td align="left" style="border: none; padding: 6px 12px;"><strong>MSSV</strong></td>
    <td align="center" style="border: none; padding: 6px 8px;"><strong>:</strong></td>
    <td align="left" style="border: none; padding: 6px 12px;"><strong>K235480106043</strong></td>
  </tr>
  <tr>
    <td align="left" style="border: none; padding: 6px 12px;"><strong>LỚP</strong></td>
    <td align="center" style="border: none; padding: 6px 8px;"><strong>:</strong></td>
    <td align="left" style="border: none; padding: 6px 12px;"><strong>K59KTP.K01</strong></td>
  </tr>
</table>

<br><br>

<p style="font-size: 19px; margin-top: 24px;"><strong>Thái Nguyên, năm 2026</strong></p>

</div>

<div style="page-break-after: always;"></div>

<div align="center">

## THÔNG TIN SINH VIÊN VÀ SẢN PHẨM

</div>

| Thông tin | Chi tiết |
| :--- | :--- |
| **Họ và tên** | Nguyễn Thị Ngọc Linh |
| **Mã sinh viên** | K235480106043 |
| **Lớp** | K59KTP.K01 |
| **Học phần** | Phát triển ứng dụng trên nền web |
| **Giảng viên hướng dẫn** | ThS. Đỗ Duy Cốp |
| **Kho lưu trữ GitHub** | [https://github.com/k235480106043-a11y/BTL_Web_NguyenThiNgocLinh](https://github.com/k235480106043-a11y/BTL_Web_NguyenThiNgocLinh) |
| **Tên miền Website 1** | [https://ntngoclinh.id.vn](https://ntngoclinh.id.vn) |
| **Tên miền Website 2** | [https://web2.ntngoclinh.id.vn](https://web2.ntngoclinh.id.vn) |

<div style="page-break-after: always;"></div>

<div align="center">

## MỤC LỤC

</div>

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
  - [2.2. Các bước thực hiện](#22-các-bước-thực-hiện)
    - [2.2.1. Xây dựng Backend API trên Node-RED](#221-xây-dựng-backend-api-trên-node-red)
    - [2.2.2. Chuyển tiếp API qua Nginx Reverse Proxy](#222-chuyển-tiếp-api-qua-nginx-reverse-proxy)
    - [2.2.3. Tích hợp Frontend gọi API](#223-tích-hợp-frontend-gọi-api)
    - [2.2.4. Kiểm thử API và phiên đăng nhập](#224-kiểm-thử-api-và-phiên-đăng-nhập)
  - [2.3. Lỗi gặp phải và cách xử lý (Bài tập 2)](#23-lỗi-gặp-phải-và-cách-xử-lý-bài-tập-2)
- [CHƯƠNG 3. TỔNG KẾT](#chương-3-tổng-kết)
  - [3.1. Kết quả đạt được](#31-kết-quả-đạt-được)
  - [3.2. Ưu điểm và hạn chế](#32-ưu-điểm-và-hạn-chế)
  - [3.3. Hướng phát triển](#33-hướng-phát-triển)

<div style="page-break-after: always;"></div>

<div align="center">

## DANH MỤC HÌNH ẢNH VÀ BẢNG BIỂU

</div>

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

<div style="page-break-after: always;"></div>

<div align="center">

## LỜI NÓI ĐẦU

</div>

&emsp;&emsp;Các trang web em làm trong học phần trước đây chỉ chạy được trên máy của mình, mở bằng địa chỉ localhost nên người khác không xem được. Bài tập lớn này yêu cầu đưa sản phẩm lên một địa chỉ thật trên Internet. Em chọn làm theo hướng dùng Docker, để mỗi thành phần như web server, API hay cơ sở dữ liệu chạy trong một container riêng và có thể dựng lại nhanh khi gặp sự cố.

&emsp;&emsp;Bài gồm hai phần. Ở phần đầu, em cài Ubuntu trên WSL2, dùng Docker Compose chạy 5 dịch vụ (Nginx, Node-RED, MariaDB, phpMyAdmin và cloudflared), rồi cho hai website chạy trên hai tên miền khác nhau thông qua Nginx và Cloudflare Tunnel. Ở phần sau, em viết API bằng Node-RED và cấu hình Nginx chuyển đường dẫn /api/ sang Node-RED, để trang web gọi API bằng `fetch()` mà không bị lỗi CORS hay Mixed Content.

&emsp;&emsp;Hệ thống chạy trên máy cá nhân của em nên chỉ truy cập được khi máy đang bật. Dữ liệu của API là dữ liệu mẫu, và MariaDB tuy đã được dựng nhưng API chưa đọc dữ liệu từ đó.

&emsp;&emsp;Báo cáo có ba chương. Chương 1 trình bày lý thuyết và các bước dựng hạ tầng đa tên miền. Chương 2 trình bày cách xây dựng API, cấu hình Reverse Proxy và gọi API từ giao diện web. Chương 3 tổng kết kết quả, nêu ưu điểm, hạn chế và hướng phát triển. Cuối mỗi chương 1 và 2 có một mục ghi lại các lỗi em gặp và cách xử lý.

&emsp;&emsp;Em xin cảm ơn ThS. Đỗ Duy Cốp đã giảng dạy và hướng dẫn học phần Phát triển ứng dụng trên nền web. Em cũng cảm ơn Bộ môn Công nghệ thông tin, Khoa Điện tử, Trường Đại học Kỹ thuật Công nghiệp - ĐHTN và các bạn lớp K59KTP.K01 đã giúp đỡ em trong quá trình làm bài. Em mong nhận được góp ý của thầy để bài hoàn thiện hơn.

<div style="page-break-after: always;"></div>

<div align="center">

## CHƯƠNG 1. XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN

</div>

### 1.1. Cơ sở lý thuyết

#### 1.1.1. Ảo hóa và WSL2

&emsp;&emsp;**Ảo hóa** (virtualization) là kỹ thuật chạy nhiều môi trường máy tính tách biệt trên cùng một máy vật lý. **WSL2** (Windows Subsystem for Linux 2) là một dạng ảo hóa như vậy: Windows chạy một nhân Linux thật bên trong một máy ảo nhẹ do Hyper-V quản lý, nhờ đó em mở được Ubuntu ngay trên Windows 11. Em dùng WSL2 vì Docker Engine cần nhân Linux để chạy container, và vì máy chủ thực tế thường chạy Linux nên các lệnh trong bài có thể dùng lại gần như nguyên vẹn khi chuyển lên máy chủ thật.

#### 1.1.2. Docker và Docker Compose

&emsp;&emsp;**Docker** đóng gói một ứng dụng cùng thư viện và cấu hình của nó vào một container. Container thực chất là một tiến trình chạy tách biệt và dùng chung nhân với hệ điều hành chủ, vì vậy khởi động nhanh và tốn ít tài nguyên hơn máy ảo. Bảng 1.1 liệt kê bốn khái niệm em dùng nhiều nhất trong bài.

<div align="center"><em>Bảng 1.1: Các khái niệm cơ bản trong Docker</em></div>

| Khái niệm | Ý nghĩa |
| :--- | :--- |
| **Image** | Bản mẫu chỉ đọc dùng để tạo container, ví dụ `nginx:alpine` |
| **Container** | Một phiên bản đang chạy của image |
| **Volume** | Nơi lưu dữ liệu bền vững, hoặc ánh xạ thư mục từ máy thật vào container |
| **Network** | Mạng ảo cho phép các container gọi nhau bằng tên dịch vụ |

&emsp;&emsp;Khi hệ thống có nhiều container, gõ lệnh `docker run` riêng cho từng cái rất dễ nhầm, nên em dùng **Docker Compose**: toàn bộ khai báo nằm trong một tệp `docker-compose.yml` và các dịch vụ được chạy chung bằng một lệnh. Trong tệp này, `services` liệt kê các dịch vụ, `ports` ánh xạ cổng của máy thật vào container, `volumes` ánh xạ thư mục hoặc lưu dữ liệu lâu dài, `networks` tạo mạng nội bộ và `restart` quy định khi nào container tự chạy lại. Riêng `depends_on` chỉ quyết định thứ tự khởi động chứ không chờ dịch vụ phía trước sẵn sàng. Em đã gặp đúng vấn đề này ở lỗi trong mục 2.3.

<div align="center"><em>Bảng 1.2: Một số lệnh Docker Compose dùng trong bài</em></div>

| Lệnh | Tác dụng |
| :--- | :--- |
| `docker compose up -d` | Tạo và chạy các dịch vụ ở chế độ nền |
| `docker compose ps` | Xem trạng thái các container |
| `docker compose logs <dịch vụ>` | Xem log của một dịch vụ |
| `docker compose down` | Dừng và xóa container, mạng của dự án |

#### 1.1.3. Tên miền và DNS

&emsp;&emsp;**Tên miền** (domain name) là địa chỉ dễ nhớ dùng thay cho địa chỉ IP, còn hệ thống **DNS** lưu các bản ghi cho biết một tên miền ứng với địa chỉ nào. Trong bài này DNS của tên miền ntngoclinh.id.vn do Cloudflare quản lý. Hai tên miền ntngoclinh.id.vn và web2.ntngoclinh.id.vn đều được trỏ về đường hầm Cloudflare Tunnel bằng bản ghi CNAME, chứ không trỏ về một địa chỉ IP cố định của máy chủ.

&emsp;&emsp;Khi trình duyệt gửi yêu cầu HTTP, tên miền người dùng gõ vào được ghi trong trường `Host` của yêu cầu. Máy chủ web đọc trường này để biết yêu cầu dành cho website nào. Đây chính là cơ sở của Virtual Host ở mục tiếp theo.

#### 1.1.4. Nginx: web server, Virtual Host và Reverse Proxy

&emsp;&emsp;**Nginx** là web server xử lý yêu cầu theo mô hình sự kiện bất đồng bộ, nên một tiến trình có thể giữ nhiều kết nối cùng lúc. Trong bài em dùng Nginx cho hai việc.

&emsp;&emsp;Việc thứ nhất là **Virtual Host**, tức là cho một máy chủ phục vụ nhiều website. Khi nhận yêu cầu, Nginx lấy trường `Host` so với `server_name` của từng khối `server` để chọn khối phù hợp. Nếu không khối nào khớp, Nginx dùng khối mặc định, là khối khai báo đầu tiên hoặc khối có `default_server`. Nhờ vậy hai tên miền cùng đi vào cổng 80 nhưng hiển thị hai website khác nhau.

&emsp;&emsp;Việc thứ hai là **Reverse Proxy**: Nginx nhận yêu cầu từ client, chuyển tiếp bằng `proxy_pass` sang dịch vụ phía sau (ở đây là Node-RED) rồi trả kết quả về cho client. Client chỉ thấy một địa chỉ duy nhất, còn dịch vụ nội bộ không phải mở trực tiếp ra Internet.

#### 1.1.5. Cloudflare Tunnel (cloudflared)

&emsp;&emsp;Bình thường, muốn đưa máy chủ ra Internet phải có IP công khai và mở cổng trên modem. **Cloudflare Tunnel** làm ngược lại: tiến trình `cloudflared` chạy trong máy của em tự tạo kết nối đi ra mạng Cloudflare. Khi có người vào tên miền, Cloudflare chuyển yêu cầu qua kết nối đó tới dịch vụ nội bộ, nên em không cần IP tĩnh hay phải cấu hình modem.

&emsp;&emsp;Về HTTPS, phần mã hóa TLS giữa trình duyệt và Cloudflare do Cloudflare đảm nhận. Đoạn từ `cloudflared` tới Nginx đi trong mạng Docker nội bộ bằng HTTP thường, vì vậy Nginx chỉ cần nghe cổng 80 mà không phải cài chứng chỉ. Đổi lại, hệ thống phụ thuộc vào Cloudflare và chỉ truy cập được khi máy đang chạy tunnel còn bật.

#### 1.1.6. MariaDB và phpMyAdmin

&emsp;&emsp;**MariaDB** là hệ quản trị cơ sở dữ liệu quan hệ, tương thích với MySQL. **phpMyAdmin** là ứng dụng web giúp quản trị MariaDB hoặc MySQL bằng giao diện đồ họa thay vì gõ lệnh SQL. Trong bài, MariaDB tự chạy tệp `init.sql` ở lần khởi động đầu tiên để tạo bảng và dữ liệu mẫu, còn phpMyAdmin dùng để xem lại kết quả đó.

#### 1.1.7. Sơ đồ kiến trúc hệ thống

&emsp;&emsp;Hình 1.1 cho thấy đường đi của một yêu cầu từ người dùng tới các dịch vụ. Node-RED chưa nối với MariaDB trong sơ đồ vì API hiện dùng dữ liệu mẫu (xem mục 3.2).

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

### 1.2. Các bước thực hiện

#### 1.2.1. Chuẩn bị môi trường Linux trên WSL2

&emsp;&emsp;Em dùng Ubuntu trên WSL2 để có môi trường giống máy chủ Linux mà không phải cài phần mềm trực tiếp lên Windows 11. WSL được cài bằng hai lệnh sau, chạy trong PowerShell với quyền Administrator:

```powershell
wsl --install -d Ubuntu
wsl -l -v
```

&emsp;&emsp;Lệnh thứ hai liệt kê các bản phân phối Linux đã cài, và cột VERSION của Ubuntu phải là 2. Thư mục dự án em tổ chức như dưới đây, mỗi dịch vụ có một thư mục cấu hình riêng để dễ tìm:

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

&emsp;&emsp;Em cài Docker Engine từ kho APT chính thức của Docker để có sẵn plugin `docker compose`. Các bước gồm cài gói phụ thuộc, thêm khóa GPG và kho của Docker, rồi cài các gói:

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

&emsp;&emsp;Lệnh cuối thêm tài khoản của em vào nhóm `docker` để không phải gõ `sudo` mỗi lần chạy Docker, và cần đăng nhập lại shell thì mới có hiệu lực. Sau khi cài xong, em kiểm tra bằng `docker --version` và `docker compose version`.

#### 1.2.3. Triển khai 5 dịch vụ bằng Docker Compose

&emsp;&emsp;Em khai báo cả 5 dịch vụ trong một tệp `docker-compose.yml`, cùng chạy trong mạng nội bộ `app_network` kiểu bridge. Bảng 1.3 tóm tắt vai trò của từng dịch vụ.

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

&emsp;&emsp;Có vài chỗ trong tệp trên cần giải thích. Cổng `"80:80"` nghĩa là cổng 80 của máy thật được chuyển vào cổng 80 của container, còn hậu tố `:ro` ở các volume của Nginx để container chỉ đọc mã nguồn mà không ghi đè được. Các container gọi nhau bằng tên dịch vụ hoặc tên container nhờ DNS nội bộ của mạng Docker, ví dụ Nginx gọi `nodered` còn `cloudflared` gọi `my_nginx`. Dữ liệu MariaDB nằm trong volume `mariadb_data` nên không mất khi xóa container, và `init.sql` chỉ chạy khi volume còn trống. Token Cloudflare em không viết thẳng vào tệp mà đọc từ biến `CLOUDFLARE_TUNNEL_TOKEN` trong tệp `.env` (sao chép từ `.env.example`), để token không bị lộ khi đẩy mã lên GitHub. Mật khẩu của MariaDB thì em để thẳng trong tệp vì chỉ chạy thử, hạn chế này em nêu lại ở mục 3.2.

&emsp;&emsp;Em khởi chạy và kiểm tra bằng ba lệnh sau, kết quả hiển thị ở Hình 1.2:

```bash
cp .env.example .env     # điền CLOUDFLARE_TUNNEL_TOKEN vào tệp .env
docker compose up -d
docker compose ps
```

&emsp;&emsp;Khi chạy `docker compose ps`, cột trạng thái của cả 5 container (`my_nginx`, `backend_nodered`, `database_mariadb`, `admin_phpmyadmin`, `tunnel_cloudflared`) đều hiển thị đang hoạt động (`Up`). Trong đó, Nginx mở cổng `80`, Node-RED mở cổng `1880`, phpMyAdmin ánh xạ cổng `8081:80`, còn MariaDB giữ cổng `3306` chỉ phục vụ nội bộ trong mạng `app_network` để hạn chế truy cập trực tiếp từ bên ngoài.

![Trạng thái 5 container sau khi chạy docker compose up -d](./images/01_wsl_docker_ps.png)
<div align="center"><em>Hình 1.2: Trạng thái 5 container sau khi chạy <code>docker compose up -d</code></em></div>

#### 1.2.4. Cấu hình Nginx cho hai website trên hai tên miền

&emsp;&emsp;Trong `nginx/nginx.conf`, em khai báo hai khối `server` cùng nghe cổng 80 và phân biệt nhau bằng `server_name`. Website 1 (ntngoclinh.id.vn) lấy mã nguồn ở `/usr/share/nginx/html/web1`, Website 2 (web2.ntngoclinh.id.vn) lấy ở `/usr/share/nginx/html/web2`.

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

&emsp;&emsp;Chỉ thị quan trọng nhất ở đây là `server_name`, vì Nginx dựa vào nó để biết khối nào xử lý yêu cầu. Em thêm `localhost` và `web2.localhost` để thử ngay trên máy. Giá trị rỗng `""` làm cho khối này nhận cả những yêu cầu không có trường `Host`, và vì là khối khai báo đầu tiên nên Website 1 cũng là website mặc định khi không tên nào khớp. Hai chỉ thị `root` và `index` cho Nginx biết thư mục mã nguồn và tệp mở đầu, còn `try_files` thử lần lượt tệp đúng với đường dẫn, rồi tới thư mục, cuối cùng trả về `index.html`. Khối `location /api/` dùng để chuyển yêu cầu API sang Node-RED, em giải thích ở mục 2.2.2.

&emsp;&emsp;Để kiểm tra, em kiểm tra cú pháp cấu hình rồi gửi hai yêu cầu tới cùng địa chỉ localhost:80 nhưng khác trường `Host`:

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

&emsp;&emsp;Hai lệnh `curl` trả về hai trang có tiêu đề khác nhau dù cùng gửi tới một địa chỉ và một cổng, chứng tỏ Nginx đã chọn website theo trường `Host`.

#### 1.2.5. Kết nối tên miền thật qua Cloudflare Tunnel

&emsp;&emsp;Đầu tiên em chuyển nameserver của tên miền ntngoclinh.id.vn sang Cloudflare để Cloudflare quản lý DNS. Sau đó, trong Cloudflare Zero Trust, em vào mục Tunnels, tạo một tunnel loại `cloudflared` tên baitaptonghop và sao chép token vào biến `CLOUDFLARE_TUNNEL_TOKEN` trong tệp `.env`. Tiếp theo em thêm hai Public Hostname là ntngoclinh.id.vn và web2.ntngoclinh.id.vn, cả hai cùng trỏ tới dịch vụ http://my_nginx:80, và Cloudflare tự tạo bản ghi CNAME tương ứng. Cuối cùng em chạy `docker compose up -d`. Khi container `tunnel_cloudflared` kết nối được, tunnel chuyển sang trạng thái Healthy như Hình 1.3.

![Cloudflare Tunnel baitaptonghop ở trạng thái Healthy với 2 tên miền](./images/02_cloudflare_tunnel.png)
<div align="center"><em>Hình 1.3: Cloudflare Tunnel baitaptonghop ở trạng thái Healthy với 2 tên miền</em></div>

&emsp;&emsp;Sau bước này cả hai website truy cập được từ Internet qua HTTPS do Cloudflare cấp, như Hình 1.4 và Hình 1.5.

![Website 1 chạy trên tên miền ntngoclinh.id.vn](./images/03_web1_domain.png)
<div align="center"><em>Hình 1.4: Website 1 chạy trên tên miền ntngoclinh.id.vn</em></div>

![Website 2 chạy độc lập trên tên miền web2.ntngoclinh.id.vn](./images/05_web2_domain.png)
<div align="center"><em>Hình 1.5: Website 2 chạy độc lập trên tên miền web2.ntngoclinh.id.vn</em></div>

### 1.3. Lỗi gặp phải và cách xử lý (Bài tập 1)

&emsp;&emsp;Trong lúc triển khai, em gặp ba lỗi dưới đây.

&emsp;&emsp;**Lỗi 1: xung đột cổng.** Khi chạy `docker compose up -d`, Docker báo `Bind for 0.0.0.0:8081 failed: port is already allocated`. Nguyên nhân là các container của bài thực hành trước được đặt `restart: always`, nên chúng tự chạy lại mỗi khi WSL2 khởi động và chiếm các cổng 80, 1880 và 8081. Em dùng `docker ps` để xem container nào đang giữ cổng, rồi dừng chúng. Cách đúng là chạy `docker compose down` trong thư mục của dự án cũ, nhưng ở đây em dừng toàn bộ bằng `docker stop $(docker ps -q)`. Lệnh này dừng mọi container trên máy nên chỉ nên dùng khi không có container nào khác cần giữ.

&emsp;&emsp;**Lỗi 2: 404 Not Found do sai đường dẫn mount.** Ở lần cấu hình đầu, hai thư mục `web1/` và `web2/` nằm ngang hàng với `docker-compose.yml`, trong khi volume lại khai báo `./html:/usr/share/nginx/html`. Vì thư mục `./html` chưa có, Docker tự tạo một thư mục rỗng và mount vào container, nên Nginx không thấy tệp nào và trả về 404. Em sửa bằng cách đưa `web1/` và `web2/` vào bên trong `./html/` để đường dẫn trên máy thật khớp với khai báo volume.

&emsp;&emsp;**Lỗi 3: Cloudflare trả về HTTP 503 (No ingress rules were defined).** Lúc này container `tunnel_cloudflared` đã kết nối thành công nhưng truy cập tên miền vẫn báo 503. Nguyên nhân là trên bảng điều khiển Cloudflare Zero Trust chưa có quy tắc định tuyến (Public Hostname) cho tên miền đang truy cập. Khi chạy với `--token`, `cloudflared` lấy bảng định tuyến từ xa trên Cloudflare, nên tham số `--url http://my_nginx:80` mà em giữ lại từ cấu hình ban đầu không thay thế được việc khai báo Public Hostname. Em khắc phục bằng cách vào Cloudflare Zero Trust khai báo đủ hai Public Hostname là `ntngoclinh.id.vn` và `web2.ntngoclinh.id.vn`, cùng trỏ tới `http://my_nginx:80`.

<div style="page-break-after: always;"></div>

<div align="center">

## CHƯƠNG 2. XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API

</div>

### 2.1. Cơ sở lý thuyết

#### 2.1.1. RESTful API và các phương thức HTTP

&emsp;&emsp;**API** (Application Programming Interface) là giao diện để các phần mềm trao đổi dữ liệu với nhau. **REST** là cách thiết kế API dựa trên HTTP, trong đó mỗi tài nguyên có một URL và được thao tác bằng các phương thức chuẩn. Bài này chỉ dùng hai phương thức là GET và POST (Bảng 2.1), cùng một số mã trạng thái trong Bảng 2.2 để biết yêu cầu thành công hay lỗi ở đâu.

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

&emsp;&emsp;**JSON** (JavaScript Object Notation) là định dạng văn bản gồm các cặp khóa/giá trị, mảng và đối tượng lồng nhau, được hầu hết ngôn ngữ lập trình và trình duyệt hỗ trợ. API `/api/tacke` của bài trả về JSON gồm các trường `ok` (bằng 1 là thành công), `msg` (thông báo), `system`, `author`, `timestamp` và `dssv`, trong đó `dssv` là mảng danh sách thành viên và mỗi phần tử có `name` và `money`.

#### 2.1.3. Node-RED và lập trình theo luồng

&emsp;&emsp;**Node-RED** là công cụ lập trình trực quan chạy trên Node.js. Mỗi chức năng là một node, các node được nối với nhau bằng dây để tạo thành một flow. Em dùng ba loại node ở Bảng 2.3, nối thành một chuỗi cho mỗi endpoint.

<div align="center"><em>Bảng 2.3: Vai trò các node Node-RED sử dụng</em></div>

| Node | Vai trò |
| :--- | :--- |
| `http in` | Mở một endpoint, nhận yêu cầu từ client |
| `function` | Chạy mã JavaScript xử lý dữ liệu trong `msg.payload` |
| `http response` | Gửi kết quả về cho client |

#### 2.1.4. Cookie và phiên đăng nhập

&emsp;&emsp;HTTP không lưu trạng thái, nghĩa là mỗi yêu cầu độc lập với yêu cầu trước. Vì vậy, để giữ trạng thái đăng nhập giữa các lần tải trang, máy chủ sau khi kiểm tra tài khoản sẽ cấp một chuỗi gọi là token phiên. Theo cách làm chuẩn, token được gửi qua tiêu đề `Set-Cookie` với các thuộc tính `HttpOnly`, `Secure` và `SameSite`. Trong bài này em làm đơn giản hơn để dễ thiết kế trên Node-RED và dễ quan sát bằng JavaScript: API trả token `ck` ngay trong thân JSON, trình duyệt lưu giá trị đó vào `document.cookie` (tên `session_token`) và gửi lại trong thân JSON ở các yêu cầu sau.

#### 2.1.5. Same-Origin Policy, CORS và Mixed Content

&emsp;&emsp;Origin của một trang gồm ba phần là giao thức, tên miền và cổng. **Same-Origin Policy** là quy tắc của trình duyệt, chỉ cho JavaScript của trang đọc phản hồi từ cùng origin với trang đó.

&emsp;&emsp;**CORS** (Cross-Origin Resource Sharing) là cơ chế để nới quy tắc trên khi máy chủ cho phép rõ ràng, thường bằng tiêu đề `Access-Control-Allow-Origin`. Nếu máy chủ không cho phép, trình duyệt không cho JavaScript đọc phản hồi của yêu cầu khác origin. **Mixed Content** là trường hợp một trang HTTPS tải tài nguyên bằng HTTP, và trình duyệt sẽ chặn yêu cầu này vì nó làm giảm độ an toàn của cả trang.

&emsp;&emsp;Nếu trang web trên tên miền HTTPS gọi thẳng cổng 1880 của Node-RED thì gặp cả hai vấn đề trên, và còn thêm một vấn đề nữa: địa chỉ `localhost` trong mã JavaScript chạy ở trình duyệt chỉ về máy của người đang xem chứ không phải máy chủ. Vì vậy em dùng Nginx Reverse Proxy để API nằm dưới cùng tên miền với giao diện. Trình duyệt chỉ gọi đường dẫn tương đối `/api/...`, cùng origin và cùng giao thức HTTPS, nên không còn CORS hay Mixed Content.

#### 2.1.6. Fetch API và xử lý bất đồng bộ

&emsp;&emsp;**Fetch API** là chuẩn của trình duyệt để gửi yêu cầu HTTP từ JavaScript và trả về một Promise. Khi kết hợp với `async/await`, mã bất đồng bộ được viết gọn như mã tuần tự: `await fetch(url)` để gửi yêu cầu, `await response.json()` để đọc dữ liệu, sau đó cập nhật giao diện (DOM). Cần kiểm tra thêm `response.ok`, vì `fetch()` chỉ báo lỗi khi mất kết nối mạng chứ không tự báo lỗi với các mã như 404 hay 500.

### 2.2. Các bước thực hiện

#### 2.2.1. Xây dựng Backend API trên Node-RED

&emsp;&emsp;Em thiết kế API trên giao diện Node-RED tại http://localhost:1880. Mỗi endpoint là một flow gồm ba node nối tiếp là `http in`, `function` và `http response`. API có bốn endpoint, mô tả ở Bảng 2.4.

<div align="center"><em>Bảng 2.4: Danh sách endpoint của API</em></div>

| Endpoint | Phương thức | Dữ liệu gửi lên | Phản hồi chính | Chức năng |
| :--- | :--- | :--- | :--- | :--- |
| `/api/tacke` | GET | Không có | JSON chứa `ok`, `msg`, `dssv` | Trả về thông tin sinh viên và danh sách `dssv` |
| `/api/login` | POST | JSON `{ "uid", "pwd" }` | JSON chứa `ok`, `fullname`, `ck` | Kiểm tra tài khoản mẫu, cấp token phiên `ck` |
| `/api/check_logined` | POST | JSON `{ "ck" }` | JSON `{ "ok": 1/0, "msg" }` | Kiểm tra chuỗi `ck` có hợp lệ không |
| `/api/mat` | POST | JSON `{ "ck" }` | JSON chứa `ok`, `data` (bảng điểm) | Trả về dữ liệu mật khi `ck` hợp lệ |

&emsp;&emsp;Dưới đây là đoạn mã trong node `function` của `GET /api/tacke` (lưu trong `nodered/flows.json`). Dữ liệu là dữ liệu mẫu được gán cứng ngay trong mã, chưa lấy từ cơ sở dữ liệu:

```javascript
msg.payload = {
  "ok": 1,
  "msg": "Truy vấn API thành công!",
  "system": "Enterprise Web Infrastructure - K59KMT",
  "author": "Nguyễn Thị Ngọc Linh",
  "timestamp": new Date().toISOString(),
  "dssv": [
    {"name": "Nguyễn Thị Ngọc Linh", "money": 999},
    {"name": "ThS. Đỗ Duy Cốp", "money": 123},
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

&emsp;&emsp;Nếu trang web trên https://ntngoclinh.id.vn gọi thẳng http://localhost:1880/api/tacke thì gặp đủ ba vấn đề đã nêu ở mục 2.1.5: khác origin, trang HTTPS gọi HTTP, và `localhost` là máy của người xem. Vì vậy em cấu hình Nginx chuyển tiếp đường dẫn `/api/` sang Node-RED:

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

&emsp;&emsp;Một yêu cầu API đi qua các thành phần theo thứ tự sau:

```text
Trình duyệt --HTTPS--> Cloudflare --Tunnel--> cloudflared --HTTP--> nginx:80
   GET /api/tacke                                               |
                                                  location /api/ (proxy_pass)
                                                                v
                                                         nodered:1880
```

&emsp;&emsp;Trong khối cấu hình trên, `resolver 127.0.0.11` là DNS nội bộ của Docker, Nginx dùng nó để tìm địa chỉ container `nodered`. Em đặt địa chỉ đích vào biến `$nodered_url` rồi mới `proxy_pass $nodered_url`, vì khi `proxy_pass` dùng biến thì Nginx chỉ phân giải tên `nodered` lúc có yêu cầu thực tế chứ không phân giải lúc khởi động (lý do ở mục 2.3). Do `proxy_pass` không kèm đường dẫn nên Nginx giữ nguyên URI gốc, và `/api/tacke` được chuyển tới Node-RED đúng là `/api/tacke`. Các dòng `proxy_set_header` giữ lại thông tin gốc của yêu cầu như `Host`, địa chỉ IP client và giao thức để Node-RED nhận được. Cần nhớ rằng HTTPS kết thúc tại Cloudflare, còn Nginx chỉ nghe cổng 80 như em đã nêu ở mục 1.1.5.

#### 2.2.3. Tích hợp Frontend gọi API

&emsp;&emsp;Website 1 gồm hai tệp `html/web1/index.html` và `html/web1/app.js`. Trong `app.js`, em dùng `fetch()` với `async/await` để gọi `/api/tacke`, nhận JSON rồi hiển thị danh sách, kèm ô lọc theo tên và phần tự tính tổng số tiền.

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

&emsp;&emsp;Hàm hoạt động theo các bước sau. Đầu tiên nó hiển thị dòng "đang tải", rồi gửi yêu cầu tới đường dẫn tương đối `/api/tacke`. Nếu mã trạng thái không phải 2xx thì nó ném lỗi để chuyển sang khối `catch`. Nếu thành công, hàm đọc JSON và kiểm tra `ok` bằng 1 và `dssv` đúng là mảng. Khi dữ liệu hợp lệ, hàm hiện thanh tìm kiếm, phần thống kê và danh sách thành viên; còn nếu dữ liệu sai định dạng thì báo lỗi cho người dùng.

&emsp;&emsp;Khi bấm nút "Lấy Dữ Liệu API (/api/tacke)" trên https://ntngoclinh.id.vn, trang hiển thị đủ 5 thành viên và tổng quỹ 3.048 VNĐ, đúng bằng 999 + 123 + 456 + 650 + 820, kèm ô tìm kiếm theo tên (Hình 2.2).

![Website 1 hiển thị dữ liệu từ API /api/tacke qua tên miền thật](./images/04_web1_api.png)
<div align="center"><em>Hình 2.2: Website 1 hiển thị dữ liệu từ API /api/tacke qua tên miền thật</em></div>

#### 2.2.4. Kiểm thử API và phiên đăng nhập

&emsp;&emsp;Ngoài trình duyệt, em kiểm thử API qua Nginx bằng `curl` để chắc rằng từng endpoint hoạt động đúng. Lệnh đầu gọi `GET /api/tacke`:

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
Content-Length: 370
Connection: keep-alive
ETag: W/"171-K41sz71MVwLyihrY1W+RHccwU0s"

{"ok":1,"msg":"Truy vấn API thành công!","system":"Enterprise Web Infrastructure - K59KMT","author":"Nguyễn Thị Ngọc Linh","timestamp":"2026-12-03T07:28:41.357Z","dssv":[{"name":"Nguyễn Thị Ngọc Linh","money":999},{"name":"ThS. Đỗ Duy Cốp","money":123},{"name":"David","money":456},{"name":"Minh Anh","money":650},{"name":"Hoàng Nam","money":820}]}
```

&emsp;&emsp;Phản hồi có mã 200, kiểu `application/json` và phần thân đúng như đoạn mã trong node `function`, cho thấy yêu cầu đã đi từ Nginx sang Node-RED thành công. Tiếp theo em đăng nhập bằng tài khoản mẫu:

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

&emsp;&emsp;Máy chủ xác nhận đăng nhập và trả về token `ck`. Em dùng đúng chuỗi này để kiểm tra phiên ở lệnh tiếp theo:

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

&emsp;&emsp;Trường `ok` bằng 1 nghĩa là token vừa cấp được API chấp nhận, nên cơ chế cấp và kiểm tra phiên hoạt động như thiết kế.

### 2.3. Lỗi gặp phải và cách xử lý (Bài tập 2)

&emsp;&emsp;Lỗi em gặp ở bài tập này là Nginx liên tục khởi động lại, và `docker logs my_nginx` báo `nginx: [emerg] host not found in upstream "nodered"`. Lúc đầu em viết thẳng `proxy_pass http://nodered:1880/api/;`. Với cách viết này, Nginx phân giải tên `nodered` ngay khi khởi động. Nếu container `nodered` khởi động chậm hơn và chưa có trong DNS nội bộ của Docker thì Nginx báo lỗi rồi thoát, sau đó `restart: always` bật nó lên lại và lỗi lặp lại. Khai báo `depends_on` không giúp được vì nó chỉ đảm bảo thứ tự khởi động, không chờ Node-RED sẵn sàng.

&emsp;&emsp;Em sửa bằng cách dùng `resolver 127.0.0.11 valid=10s;` và gán địa chỉ đích vào biến (`set $nodered_url "http://nodered:1880"; proxy_pass $nodered_url;`). Khi đó Nginx chỉ phân giải tên khi có yêu cầu thực tế nên không còn thoát lúc khởi động. Sau khi sửa, Nginx khởi động ổn định trong các lần em chạy thử.

<div style="page-break-after: always;"></div>

<div align="center">

## CHƯƠNG 3. TỔNG KẾT

</div>

### 3.1. Kết quả đạt được

&emsp;&emsp;Em đã hoàn thành các nội dung chính của đề bài. Môi trường Ubuntu trên WSL2 đã cài đủ Docker Engine và Docker Compose. Một tệp `docker-compose.yml` chạy cùng lúc 5 dịch vụ là `nginx`, `nodered`, `mariadb`, `phpmyadmin` và `cloudflared`. Nginx phục vụ hai website độc lập trên hai tên miền thật ntngoclinh.id.vn và web2.ntngoclinh.id.vn, được đưa ra Internet qua Cloudflare Tunnel với HTTPS tự động. API xây dựng bằng Node-RED đi qua Nginx Reverse Proxy và được trang web gọi bằng `fetch()` mà không phát sinh lỗi CORS hay Mixed Content. Toàn bộ mã nguồn, tệp cấu hình, báo cáo và ảnh minh chứng được đưa lên GitHub ở chế độ công khai.

&emsp;&emsp;Qua bài tập lớn, em hiểu cách đóng gói và điều phối nhiều dịch vụ bằng Docker Compose, và hiểu Virtual Host của Nginx phân biệt các website dựa vào trường `Host` của HTTP. Em cũng hiểu vì sao Reverse Proxy giải quyết được CORS và Mixed Content: nó đưa giao diện và API về cùng một origin. Ngoài ra em biết cách đưa một hệ thống nội bộ ra Internet bằng Cloudflare Tunnel mà không phải mở cổng, cách xây dựng API bằng Node-RED và gọi API từ JavaScript bằng `fetch()`. Về kỹ năng, em tập đọc log container bằng `docker logs` để tìm nguyên nhân lỗi, và kiểm thử từng lớp (Nginx, API, giao diện) bằng `curl` trước khi thử trên trình duyệt.

### 3.2. Ưu điểm và hạn chế

&emsp;&emsp;Ưu điểm lớn nhất của cách làm này là cả hệ thống khởi chạy chỉ bằng một lệnh `docker compose up -d`, nên dễ sao chép sang máy khác. Nhờ Cloudflare Tunnel, em không cần mở cổng hay thuê IP tĩnh. Hai website và API dùng chung một điểm vào là Nginx, nên cấu hình gọn và dễ kiểm soát.

&emsp;&emsp;Hạn chế quan trọng nhất là API đang dùng dữ liệu gán cứng trong node `function` chứ chưa truy vấn MariaDB, vì vậy MariaDB và phpMyAdmin hiện chưa phục vụ chức năng nào của ứng dụng. Mật khẩu cơ sở dữ liệu cũng đang viết thẳng trong `docker-compose.yml`. Cơ chế đăng nhập mới ở mức minh họa: mật khẩu chưa được băm, token `ck` được lưu bằng `document.cookie` ở phía client thay vì `Set-Cookie` với `HttpOnly`, và việc kiểm tra phiên chưa dùng đến cơ sở dữ liệu. Về mạng, các cổng 80, 1880 và 8081 đang mở trên máy, trong đó 1880 và 8081 là cổng quản trị chưa có xác thực. Ngoài ra các image dùng thẻ `latest` nên phiên bản có thể đổi giữa các lần chạy, và hệ thống chỉ hoạt động khi máy cá nhân của em đang bật.

### 3.3. Hướng phát triển

&emsp;&emsp;Việc đầu tiên em muốn làm tiếp là nối Node-RED với MariaDB để API đọc dữ liệu thật, vì như vậy hai dịch vụ cơ sở dữ liệu mới thực sự được dùng. Về bảo mật, em sẽ chuyển mật khẩu và khóa sang tệp `.env`, bật xác thực cho Node-RED và phpMyAdmin hoặc chỉ cho truy cập nội bộ (ví dụ mở cổng dạng `127.0.0.1:8081:80`), đồng thời cố định phiên bản của các image thay cho `latest`. Với phần đăng nhập, em sẽ băm mật khẩu, cấp phiên qua `Set-Cookie` (`HttpOnly`, `Secure`) và đặt thời hạn hết hạn cho phiên. Cuối cùng, em muốn đưa hệ thống lên một máy chủ đám mây (VPS) để nó chạy liên tục mà không phụ thuộc máy cá nhân.
