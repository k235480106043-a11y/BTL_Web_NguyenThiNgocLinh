<div align="center">

### TRƯỜNG ĐẠI HỌC KỸ THUẬT CÔNG NGHIỆP THÁI NGUYÊN
### KHOA ĐIỆN TỬ
#### BỘ MÔN: CÔNG NGHỆ THÔNG TIN
----------- 📖 -----------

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

---

## MỤC LỤC

- [LỜI NÓI ĐẦU](#lời-nói-đầu)
- [CHƯƠNG 1. BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN](#chương-1-bài-tập-1-xây-dựng-hạ-tầng-máy-chủ-và-triển-khai-đa-tên-miền)
  - [1.1. Cơ sở lý thuyết](#11-cơ-sở-lý-thuyết)
    - [1.1.1. Ảo hóa và WSL2](#111-ảo-hóa-và-wsl2)
    - [1.1.2. Docker và Docker Compose](#112-docker-và-docker-compose)
    - [1.1.3. Nginx: Web Server, Virtual Host và Reverse Proxy](#113-nginx-web-server-virtual-host-và-reverse-proxy)
    - [1.1.4. Cloudflare Tunnel (cloudflared)](#114-cloudflare-tunnel-cloudflared)
    - [1.1.5. Sơ đồ kiến trúc hệ thống](#115-sơ-đồ-kiến-trúc-hệ-thống)
  - [1.2. Các bước thực hiện](#12-các-bước-thực-hiện)
    - [1.2.1. Thiết lập môi trường hệ điều hành Linux (WSL2)](#121-thiết-lập-môi-trường-hệ-điều-hành-linux-wsl2)
    - [1.2.2. Cài đặt Docker và Docker Compose](#122-cài-đặt-docker-và-docker-compose)
    - [1.2.3. Triển khai hệ thống 5 dịch vụ bằng Docker Compose](#123-triển-khai-hệ-thống-5-dịch-vụ-bằng-docker-compose)
    - [1.2.4. Cấu hình Nginx chạy 02 Website với 02 tên miền khác nhau](#124-cấu-hình-nginx-chạy-02-website-với-02-tên-miền-khác-nhau)
    - [1.2.5. Kết nối tên miền thực tế qua Cloudflare Tunnel](#125-kết-nối-tên-miền-thực-tế-qua-cloudflare-tunnel)
  - [1.3. Tổng kết và bài học kinh nghiệm (Bài tập 1)](#13-tổng-kết-và-bài-học-kinh-nghiệm-bài-tập-1)
- [CHƯƠNG 2. BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API](#chương-2-bài-tập-2-xây-dựng-và-tích-hợp-dịch-vụ-api)
  - [2.1. Cơ sở lý thuyết](#21-cơ-sở-lý-thuyết)
    - [2.1.1. RESTful API và các phương thức HTTP](#211-restful-api-và-các-phương-thức-http)
    - [2.1.2. Định dạng dữ liệu JSON](#212-định-dạng-dữ-liệu-json)
    - [2.1.3. Node-RED và lập trình theo luồng (Flow-based)](#213-node-red-và-lập-trình-theo-luồng-flow-based)
    - [2.1.4. Chính sách cùng nguồn gốc, CORS và Mixed Content](#214-chính-sách-cùng-nguồn-gốc-cors-và-mixed-content)
    - [2.1.5. Fetch API và xử lý bất đồng bộ](#215-fetch-api-và-xử-lý-bất-đồng-bộ)
  - [2.2. Các bước thực hiện](#22-các-bước-thực-hiện)
    - [2.2.1. Phát triển Backend API trên Node-RED](#221-phát-triển-backend-api-trên-node-red)
    - [2.2.2. Định tuyến API qua Nginx Reverse Proxy (Chống lỗi CORS)](#222-định-tuyến-api-qua-nginx-reverse-proxy-chống-lỗi-cors)
    - [2.2.3. Tích hợp Frontend HTML/JavaScript gọi API](#223-tích-hợp-frontend-htmljavascript-gọi-api)
  - [2.3. Tổng kết và bài học kinh nghiệm (Bài tập 2)](#23-tổng-kết-và-bài-học-kinh-nghiệm-bài-tập-2)
- [CHƯƠNG 3. TỔNG KẾT](#chương-3-tổng-kết)
  - [3.1. Kết quả đạt được](#31-kết-quả-đạt-được)
  - [3.2. Ưu điểm và hạn chế](#32-ưu-điểm-và-hạn-chế)
  - [3.3. Hướng phát triển](#33-hướng-phát-triển)
  - [3.4. Kiến thức và kỹ năng rút ra](#34-kiến-thức-và-kỹ-năng-rút-ra)

<div style="page-break-after: always;"></div>

## LỜI NÓI ĐẦU

&emsp;&emsp;Một sản phẩm web chỉ thực sự có giá trị khi người dùng ở bất kỳ đâu cũng truy cập được qua một tên miền thật, ổn định và an toàn. Tuy nhiên, với người mới học lập trình web, bước từ một trang HTML chạy trên máy cá nhân đến một hệ thống công khai trên Internet thường là rào cản lớn: phải biết cài đặt máy chủ, cấu hình web server, tách các dịch vụ riêng biệt, xử lý tên miền và đảm bảo kết nối bảo mật HTTPS. Việc dùng IP tĩnh hay mở port trên modem lại vừa tốn kém vừa tiềm ẩn rủi ro an ninh. Các công nghệ như Docker (đóng gói ứng dụng thành container), Nginx (web server và reverse proxy), Node-RED (xây dựng API bằng lập trình trực quan) và Cloudflare Tunnel (đưa dịch vụ nội bộ ra Internet không cần mở port) đang được sử dụng rộng rãi trong thực tế để giải quyết những vấn đề trên. Vì vậy, em chọn đề tài "Triển khai hạ tầng Web đa tên miền và dịch vụ API với Docker" để vừa thực hành đúng yêu cầu của học phần, vừa tiếp cận quy trình triển khai gần với môi trường làm việc thực tế.

&emsp;&emsp;Mục tiêu của đề tài là xây dựng môi trường Linux và triển khai hệ thống nhiều dịch vụ bằng Docker Compose; chạy độc lập hai website trên hai tên miền thật thông qua Nginx và Cloudflare Tunnel; đồng thời xây dựng một RESTful API bằng Node-RED, cấu hình Reverse Proxy để giao diện web gọi API bằng JavaScript mà không gặp lỗi CORS hay Mixed Content. Về phạm vi, báo cáo gồm hai bài tập: Bài tập 1 tập trung vào hạ tầng máy chủ và triển khai đa tên miền, Bài tập 2 kế thừa hạ tầng đó để xây dựng, định tuyến và tích hợp dịch vụ API. Hệ thống chạy trên môi trường WSL2 (Ubuntu) của máy cá nhân, dữ liệu mẫu chỉ phục vụ minh họa và chưa hướng tới triển khai thương mại.

&emsp;&emsp;Ngoài Lời nói đầu, báo cáo gồm ba chương. Chương 1 trình bày cơ sở lý thuyết, các bước xây dựng hạ tầng và triển khai đa tên miền của Bài tập 1. Chương 2 trình bày cơ sở lý thuyết, các bước xây dựng API, định tuyến qua Reverse Proxy và tích hợp Frontend của Bài tập 2; cuối mỗi chương đều có phần tổng kết và bài học kinh nghiệm. Chương 3 tổng kết kết quả đạt được, ưu điểm, hạn chế, hướng phát triển và những kiến thức rút ra.

&emsp;&emsp;Em xin gửi lời cảm ơn chân thành đến **TS. Đỗ Duy Cốp**, giảng viên hướng dẫn học phần Phát triển ứng dụng trên nền web, người đã truyền đạt kiến thức, định hướng cách tiếp cận và đưa ra những yêu cầu cụ thể giúp em hoàn thành bài tập lớn này. Em cũng xin cảm ơn Khoa Điện tử - Bộ môn Công nghệ thông tin, Trường Đại học Kỹ thuật Công nghiệp - Đại học Thái Nguyên đã tạo điều kiện học tập và thực hành, cảm ơn các bạn trong lớp K59KTP.K01 đã trao đổi, góp ý trong quá trình làm bài. Do còn hạn chế về kiến thức và kinh nghiệm, báo cáo chắc chắn không tránh khỏi thiếu sót, em rất mong nhận được sự góp ý của thầy để hoàn thiện hơn. Em xin chân thành cảm ơn!

<div style="page-break-after: always;"></div>

## CHƯƠNG 1. BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN

### 1.1. Cơ sở lý thuyết

#### 1.1.1. Ảo hóa và WSL2
Ảo hóa (Virtualization) là kỹ thuật tạo ra nhiều môi trường máy tính độc lập (máy ảo) trên cùng một máy vật lý. **WSL2 (Windows Subsystem for Linux 2)** chạy một nhân Linux thật trong máy ảo siêu nhẹ do Hyper-V quản lý, cho phép dùng Ubuntu ngay trên Windows với hiệu năng gần như Linux gốc và hỗ trợ Docker đầy đủ.

#### 1.1.2. Docker và Docker Compose
Docker đóng gói ứng dụng cùng thư viện và cấu hình vào một container: tiến trình chạy cô lập, dùng chung nhân hệ điều hành nên nhẹ hơn máy ảo. Các khái niệm chính:

<div align="center"><em>Bảng 1.1: Các khái niệm cơ bản trong Docker</em></div>

| Khái niệm | Ý nghĩa |
| :--- | :--- |
| **Image** | Bản mẫu chỉ đọc dùng để tạo container (ví dụ `nginx:alpine`) |
| **Container** | Phiên bản đang chạy của một image |
| **Volume** | Nơi lưu dữ liệu bền vững hoặc ánh xạ thư mục từ máy thật vào container |
| **Network** | Mạng ảo cho phép các container gọi nhau bằng tên dịch vụ |

**Docker Compose** mô tả toàn bộ hệ thống nhiều container trong một tệp `docker-compose.yml` (kiến trúc Microservices) và quản lý bằng các lệnh `docker compose up -d`, `docker compose ps`, `docker compose logs`.

#### 1.1.3. Nginx: Web Server, Virtual Host và Reverse Proxy
Nginx là web server hiệu năng cao, xử lý theo mô hình sự kiện bất đồng bộ.
- **Virtual Host (Server Block):** Một máy chủ phục vụ nhiều website. Nginx so khớp trường `Host` trong HTTP request với `server_name` để chọn khối `server` tương ứng, nhờ đó 2 tên miền cùng chạy trên một cổng `80` nhưng hiển thị 2 website khác nhau.
- **Reverse Proxy:** Nginx nhận yêu cầu từ client rồi chuyển tiếp (`proxy_pass`) tới dịch vụ phía sau (ở đây là Node-RED) và trả kết quả về. Client chỉ thấy một địa chỉ duy nhất, dịch vụ nội bộ không bị lộ ra Internet.

#### 1.1.4. Cloudflare Tunnel (cloudflared)
Thông thường muốn đưa máy chủ ra Internet phải có IP tĩnh và mở port trên modem. **Cloudflare Tunnel** đảo ngược cách làm này: tiến trình `cloudflared` trong máy chủ chủ động tạo kết nối đi ra (outbound) tới mạng Cloudflare. Khi người dùng truy cập tên miền, Cloudflare chuyển lưu lượng qua đường hầm này vào Nginx. Ưu điểm: không cần mở port, không cần IP tĩnh, tự động có HTTPS, ẩn địa chỉ máy chủ thật.

#### 1.1.5. Sơ đồ kiến trúc hệ thống

```text
 Người dùng (Internet)
        |  HTTPS
        v
 [ Cloudflare ]  ntngoclinh.id.vn / web2.ntngoclinh.id.vn
        |  Tunnel (kết nối outbound)
        v
 [ cloudflared ] ---> [ nginx :80 ] --+--> /usr/share/nginx/html/web1
                                      +--> /usr/share/nginx/html/web2
                                      +--> /api/  --> [ nodered :1880 ]
                                                             |
 [ phpmyadmin :8081 ] ---------------------------> [ mariadb :3306 ]
        (tất cả chạy trong mạng Docker app_network)
```
<div align="center"><em>Hình 1.1: Sơ đồ kiến trúc tổng thể hệ thống</em></div>

---

### 1.2. Các bước thực hiện

#### 1.2.1. Thiết lập môi trường hệ điều hành Linux (WSL2)
Để mô phỏng môi trường máy chủ Linux sát với thực tế triển khai và tránh xung đột phần mềm trực tiếp trên Windows 11, hệ thống sử dụng **Ubuntu chạy trên nền tảng ảo hóa WSL2 (Windows Subsystem for Linux)**.

Cấu trúc thư mục gốc của dự án tuân thủ quy tắc định danh sinh viên:

```text
BTL_Web_NguyenThiNgocLinh/
├── docker-compose.yml       # Tệp điều phối 5 dịch vụ container
├── .env.example             # Mẫu cấu hình biến môi trường (Token Cloudflare)
├── .gitignore               # Loại trừ tệp nhạy cảm (.env) và file tạm
├── nginx/
│   └── nginx.conf           # Cấu hình Virtual Host đa tên miền & Reverse Proxy
├── nodered/
│   └── flows.json           # Luồng xử lý Backend API trên Node-RED
├── mariadb/
│   └── init.sql             # Script tự động tạo bảng và dữ liệu mẫu MariaDB
├── html/
│   ├── web1/                # Mã nguồn Website 1 (index.html, app.js)
│   └── web2/                # Mã nguồn Website 2 (index.html)
├── images/                  # Thư mục lưu ảnh chụp toàn màn hình minh chứng
└── README.md                # Tài liệu báo cáo Bài tập lớn
```

#### 1.2.2. Cài đặt Docker và Docker Compose
Trên môi trường Ubuntu (WSL2), tiến hành cập nhật hệ thống, thêm khóa GPG chính thức của Docker và cài đặt Docker Engine cùng plugin `docker-compose`:

```bash
# 1. Cập nhật hệ thống và cài đặt các gói phụ thuộc
sudo apt update
sudo apt install -y ca-certificates curl gnupg

# 2. Thêm khóa GPG chính thức của Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# 3. Thêm kho lưu trữ Docker vào nguồn APT
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 4. Cài đặt Docker Compose plugin
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

#### 1.2.3. Triển khai hệ thống 5 dịch vụ bằng Docker Compose
Tệp `docker-compose.yml` điều phối đồng thời 5 dịch vụ chạy trong cùng một mạng nội bộ `app_network` (`driver: bridge`):
- **`nginx` (`my_nginx`):** Web Server lắng nghe cổng `80`, định tuyến đa tên miền và làm Reverse Proxy.
- **`nodered` (`backend_nodered`):** Dịch vụ Backend API lắng nghe cổng `1880`.
- **`mariadb` (`database_mariadb`):** Hệ quản trị cơ sở dữ liệu MariaDB, tự động chạy `./mariadb/init.sql` khi khởi động lần đầu.
- **`phpmyadmin` (`admin_phpmyadmin`):** Giao diện web quản trị cơ sở dữ liệu ở cổng `8081`.
- **`cloudflared` (`tunnel_cloudflared`):** Kết nối đường hầm bảo mật đưa hệ thống ra Internet qua tên miền thật.

Trích đoạn cấu hình tệp `docker-compose.yml`:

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

Khởi chạy toàn bộ 5 dịch vụ bằng lệnh `docker compose up -d` và kiểm tra trạng thái bằng `docker compose ps`:

![Trạng thái 5 container Docker đang chạy trên Ubuntu WSL2](./images/01_wsl_docker_ps.png)
<div align="center"><em>Hình 1.2: Trạng thái 5 container Docker đang chạy trên Ubuntu WSL2</em></div>

#### 1.2.4. Cấu hình Nginx chạy 02 Website với 02 tên miền khác nhau
Trong tệp `nginx/nginx.conf`, khai báo hai khối `server` độc lập cùng lắng nghe ở cổng `80` nhưng phân biệt dựa vào trường `server_name`:
- **Website 1 (`ntngoclinh.id.vn`):** Trỏ thư mục gốc tới `/usr/share/nginx/html/web1`.
- **Website 2 (`web2.ntngoclinh.id.vn`):** Trỏ thư mục gốc tới `/usr/share/nginx/html/web2`.

```nginx
# WEBSITE 1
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

# WEBSITE 2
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

#### 1.2.5. Kết nối tên miền thực tế qua Cloudflare Tunnel
Trên bảng điều khiển Cloudflare Zero Trust (`baitaptonghop`), cấu hình 2 tên miền phụ `ntngoclinh.id.vn` và `web2.ntngoclinh.id.vn` cùng định tuyến vào dịch vụ `http://my_nginx:80`. Khi container `tunnel_cloudflared` kết nối thành công, trạng thái Tunnel chuyển sang **Healthy**:

![Cấu hình Cloudflare Tunnel Healthy với 2 tên miền thực tế](./images/02_cloudflare_tunnel.png)
<div align="center"><em>Hình 1.3: Cấu hình Cloudflare Tunnel (baitaptonghop) trạng thái Healthy với 2 tên miền thực tế</em></div>

Kết quả truy cập thực tế qua Internet bằng tên miền thật (có chứng chỉ HTTPS tự động từ Cloudflare) cho thấy cả 2 website đều hiển thị đầy đủ thông tin định danh sinh viên:

![Website 1 chạy thực tế trên tên miền ntngoclinh.id.vn](./images/03_web1_domain.png)
<div align="center"><em>Hình 1.4: Website 1 chạy thực tế trên tên miền ntngoclinh.id.vn</em></div>

![Website 2 chạy độc lập trên tên miền web2.ntngoclinh.id.vn](./images/05_web2_domain.png)
<div align="center"><em>Hình 1.5: Website 2 chạy độc lập trên tên miền web2.ntngoclinh.id.vn</em></div>

---

### 1.3. Tổng kết và bài học kinh nghiệm (Bài tập 1)

Trong quá trình triển khai hạ tầng ở Bài tập 1, bản thân đã gặp và tự xử lý thành công 3 lỗi kỹ thuật thực tế sau:

1. **Lỗi xung đột cổng mạng (`Bind for 0.0.0.0:8081 failed: port is already allocated`):**
   - *Nguyên nhân:* Các container của bài thực hành trước đó được cấu hình `restart: always` nên tự động chạy ngầm khi khởi động WSL2, chiếm dụng các cổng `80`, `1880`, `8081`.
   - *Cách khắc phục:* Kiểm tra và dừng toàn bộ container cũ bằng lệnh `docker stop $(docker ps -q)` trước khi khởi chạy cụm container mới.
2. **Lỗi `404 Not Found` do lệch đường dẫn Mount Volume trong Nginx:**
   - *Nguyên nhân:* Ở lần cấu hình đầu tiên, các thư mục `web1/` và `web2/` đặt ngang hàng với `docker-compose.yml` nhưng lại khai báo mount `- ./html:/usr/share/nginx/html`, khiến Docker tạo ra thư mục `./html` rỗng và ghi đè lên container.
   - *Cách khắc phục:* Quy hoạch lại cấu trúc chuẩn bằng cách đưa cả `web1/` và `web2/` vào bên trong thư mục cha `./html/` để đường dẫn giữa máy thật và container khớp nhau hoàn toàn.
3. **Lỗi Cloudflare trả về `HTTP ERROR 503` (`No ingress rules were defined`):**
   - *Nguyên nhân:* Container `cloudflared` kết nối tới Cloudflare nhưng chưa đồng bộ kịp bảng cấu hình đường dẫn từ xa.
   - *Cách khắc phục:* Bổ sung tham số `--url http://my_nginx:80` trực tiếp vào lệnh chạy của `cloudflared` để đảm bảo mọi lưu lượng từ các tên miền đi qua đường hầm đều được chuyển thẳng tới Nginx phân luồng.
4. **Kiến thức rút ra:** Nắm vững cách đóng gói đa dịch vụ bằng Docker Compose, cơ chế Virtual Host của Nginx dựa trên HTTP `Host` header và giải pháp đưa hệ thống nội bộ ra Internet an toàn mà không cần mở port modem hay thuê IP tĩnh.

<div style="page-break-after: always;"></div>

## CHƯƠNG 2. BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API

### 2.1. Cơ sở lý thuyết

#### 2.1.1. RESTful API và các phương thức HTTP
API (Application Programming Interface) là giao diện để các phần mềm trao đổi dữ liệu với nhau. REST là phong cách thiết kế API dựa trên giao thức HTTP, trong đó mỗi tài nguyên có một địa chỉ (URL) và được thao tác bằng các phương thức chuẩn:

<div align="center"><em>Bảng 2.1: Các phương thức HTTP sử dụng trong bài</em></div>

| Phương thức | Mục đích | Ví dụ trong bài |
| :--- | :--- | :--- |
| **GET** | Lấy dữ liệu | `GET /api/tacke` |
| **POST** | Gửi dữ liệu để xử lý | `POST /api/login`, `POST /api/mat` |

Mã phản hồi thường gặp: `200` thành công, `404` không tìm thấy, `502` lỗi cổng proxy, `503` dịch vụ chưa sẵn sàng.

#### 2.1.2. Định dạng dữ liệu JSON
JSON (JavaScript Object Notation) là định dạng văn bản nhẹ, dễ đọc, gồm cặp khóa/giá trị, mảng và đối tượng lồng nhau; được hầu hết ngôn ngữ và trình duyệt hỗ trợ. API trong bài trả về trường `ok` (trạng thái), `msg` (thông báo) và `dssv` (mảng danh sách sinh viên).

#### 2.1.3. Node-RED và lập trình theo luồng (Flow-based)
Node-RED là công cụ lập trình trực quan chạy trên Node.js: các node được nối với nhau bằng dây để tạo thành flow. Ba node dùng trong bài:

<div align="center"><em>Bảng 2.2: Vai trò các node sử dụng trong Node-RED</em></div>

| Node | Vai trò |
| :--- | :--- |
| **`http in`** | Mở một endpoint, nhận request từ client |
| **`function`** | Chứa mã JavaScript xử lý dữ liệu (`msg.payload`) |
| **`http response`** | Gửi kết quả trả về cho client |

#### 2.1.4. Chính sách cùng nguồn gốc, CORS và Mixed Content
- **Same-Origin Policy:** Trình duyệt chỉ cho JavaScript đọc phản hồi từ cùng một origin (giao thức + tên miền + cổng).
- **CORS (Cross-Origin Resource Sharing):** Cơ chế cho phép nới lỏng quy tắc trên khi máy chủ cho phép rõ ràng. Gọi `http://localhost:1880` từ trang `https://ntngoclinh.id.vn` là khác origin nên bị chặn.
- **Mixed Content:** Trang HTTPS không được tải tài nguyên HTTP; trình duyệt chặn các yêu cầu này.
- **Giải pháp trong bài:** Dùng Nginx Reverse Proxy để API và giao diện cùng nằm dưới một tên miền, trình duyệt chỉ gọi đường dẫn tương đối `/api/...`, nên không phát sinh cả hai lỗi trên.

#### 2.1.5. Fetch API và xử lý bất đồng bộ
Fetch API là chuẩn của trình duyệt để gửi yêu cầu HTTP từ JavaScript, trả về Promise. Kết hợp `async/await` giúp mã bất đồng bộ viết gọn như mã tuần tự: `await fetch(url)` rồi `await response.json()` để lấy dữ liệu và cập nhật giao diện (DOM).

---

### 2.2. Các bước thực hiện

#### 2.2.1. Phát triển Backend API trên Node-RED
Truy cập giao diện quản trị Node-RED tại `http://localhost:1880` để thiết kế các luồng API bằng mô hình kết nối trực quan: **`http in`** → **`function`** → **`http response`**.
- **Endpoint chính `GET /api/tacke`:** Xử lý trong node `function`, trả về dữ liệu JSON chuẩn gồm trạng thái `ok: 1`, thông báo `msg`, thông tin sinh viên và danh sách `dssv` (tên thành viên kèm số tiền `money`).
- **Mở rộng thêm các Endpoint xác thực Cookie:** Tích hợp thêm `POST /api/login`, `POST /api/check_logined`, và `POST /api/mat` nhằm kiểm chứng cơ chế cấp phát và kiểm tra Session Token bảo vệ dữ liệu cá nhân.

Trích đoạn mã xử lý trong node `function` của Endpoint `GET /api/tacke` (`nodered/flows.json`):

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

Minh chứng sơ đồ các luồng API đang hoạt động trên Node-RED:

![Sơ đồ các luồng REST API xây dựng trên Node-RED](./images/06_nodered_flow.png)
<div align="center"><em>Hình 2.1: Sơ đồ các luồng REST API xây dựng trên Node-RED (localhost:1880)</em></div>

#### 2.2.2. Định tuyến API qua Nginx Reverse Proxy (Chống lỗi CORS)
Nếu trang web (chạy ở cổng `80` / HTTPS `443`) gọi trực tiếp tới `http://localhost:1880/api/tacke`, trình duyệt sẽ chặn ngay lập tức do vi phạm chính sách bảo mật **CORS (Cross-Origin Resource Sharing)** và **Mixed Content** (trang HTTPS gọi API HTTP).

Để giải quyết triệt để, Nginx được cấu hình làm Reverse Proxy cho đường dẫn `/api/`:
- Client chỉ cần gửi yêu cầu tới đường dẫn tương đối `/api/tacke` (cùng tên miền, cùng giao thức HTTPS).
- Nginx tiếp nhận và chuyển tiếp ngầm nội bộ sang container Node-RED tại cổng `1880` thông qua DNS nội bộ của Docker (`resolver 127.0.0.11`).

#### 2.2.3. Tích hợp Frontend HTML/JavaScript gọi API
Tại Website 1 (`html/web1/index.html` và `html/web1/app.js`), sử dụng `fetch()` bất đồng bộ (`async/await`) để gọi API `/api/tacke`, nhận dữ liệu JSON trả về và hiển thị danh sách trực quan kèm chức năng lọc tìm kiếm theo tên và tự động tính tổng số tiền:

```javascript
async function fetchApiData() {
    const statusDiv = document.getElementById('statusMessage');
    statusDiv.innerHTML = 'Đang tải dữ liệu từ API Node-RED...';

    try {
        const response = await fetch('/api/tacke');
        const data = await response.json();

        if (data.ok === 1 && Array.isArray(data.dssv)) {
            studentsData = data.dssv;
            renderStudents(studentsData);
        }
    } catch (err) {
        statusDiv.innerHTML = 'Lỗi kết nối tới Reverse Proxy /api/tacke';
    }
}
```

Kết quả thực tế khi bấm nút **"Lấy Dữ Liệu API (/api/tacke)"** trên tên miền thật `https://ntngoclinh.id.vn` (hiển thị đủ 5 thành viên, tự động thống kê tổng quỹ `3.048 VNĐ` và thanh tìm kiếm nhanh):

![Kết quả giao diện Web 1 gọi API /api/tacke thành công qua tên miền thật](./images/04_web1_api.png)
<div align="center"><em>Hình 2.2: Kết quả giao diện Web 1 gọi API /api/tacke thành công qua tên miền thật</em></div>

---

### 2.3. Tổng kết và bài học kinh nghiệm (Bài tập 2)

Trong quá trình tích hợp API ở Bài tập 2, bản thân đã gặp và giải quyết các vấn đề kỹ thuật sau:

1. **Lỗi `nginx: [emerg] host not found in upstream "nodered"` khiến container Nginx liên tục bị `Restarting`:**
   - *Nguyên nhân:* Khi viết cứng `proxy_pass http://nodered:1880/api/;`, Nginx thực hiện phân giải tên miền `nodered` ngay tại thời điểm khởi động. Nếu container `nodered` khởi động chậm hơn một chút và chưa kịp đăng ký vào DNS nội bộ của Docker, Nginx sẽ báo lỗi và tự thoát.
   - *Cách khắc phục:* Sử dụng kết hợp bộ phân giải DNS nội bộ của Docker (`resolver 127.0.0.11 valid=10s;`) và gán địa chỉ đích vào biến (`set $nodered_url "http://nodered:1880"; proxy_pass $nodered_url;`). Cách này giúp Nginx chỉ phân giải tên miền khi có request thực tế, giúp container khởi động ổn định 100%.
2. **Hiểu rõ bản chất cơ chế Reverse Proxy xử lý CORS & Mixed Content:**
   - Khi chạy qua tên miền thật HTTPS của Cloudflare, việc gọi trực tiếp `http://IP:1880` từ JavaScript sẽ bị trình duyệt chặn ngay lập tức. Nhờ định tuyến `/api/` qua Nginx Reverse Proxy, trình duyệt chỉ giao tiếp với một nguồn duy nhất (Same-Origin), đảm bảo an toàn và không phát sinh lỗi bảo mật.
3. **Kiến thức rút ra:** Thành thạo quy trình xây dựng API trên Node-RED, cách kết hợp Frontend (`fetch API`) với Backend thông qua Reverse Proxy, đồng thời nắm vững kỹ năng đọc log container (`docker logs`) để truy vết và xử lý nhanh các sự cố mạng nội bộ trong Docker.

<div style="page-break-after: always;"></div>

## CHƯƠNG 3. TỔNG KẾT

### 3.1. Kết quả đạt được
Sau quá trình thực hiện, bài tập lớn đã hoàn thành đầy đủ các yêu cầu của đề bài:
- Dựng môi trường Linux bằng WSL2 (Ubuntu), cài đặt Docker và Docker Compose.
- Triển khai đồng thời 5 dịch vụ bằng một tệp `docker-compose.yml`: `nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`.
- Cấu hình Nginx chạy 02 website độc lập trên hai tên miền thật `ntngoclinh.id.vn` và `web2.ntngoclinh.id.vn`, công khai ra Internet qua Cloudflare Tunnel với HTTPS tự động.
- Xây dựng RESTful API bằng Node-RED (`http in`, `function`, `http response`), định tuyến qua Nginx Reverse Proxy và tích hợp vào giao diện bằng `fetch()`, không gặp lỗi CORS hay Mixed Content.
- Toàn bộ mã nguồn, tệp cấu hình, báo cáo Markdown và ảnh minh chứng được đưa lên GitHub ở chế độ công khai.

### 3.2. Ưu điểm và hạn chế

<div align="center"><em>Bảng 3.1: Đánh giá ưu điểm và hạn chế của hệ thống</em></div>

| Nội dung | Chi tiết |
| :--- | :--- |
| **Ưu điểm** | Toàn bộ hệ thống khởi chạy chỉ bằng một lệnh `docker compose up -d`; dễ sao chép sang máy khác. Không cần mở port hay IP tĩnh nhờ Cloudflare Tunnel. Hai website và API dùng chung một cổng vào là Nginx nên gọn và an toàn hơn. |
| **Hạn chế** | Dữ liệu API hiện được gán cứng trong node `function`, chưa đọc trực tiếp từ MariaDB. Mật khẩu cơ sở dữ liệu đang viết trong `docker-compose.yml`. Cơ chế đăng nhập mới ở mức minh họa (chưa băm mật khẩu, chưa kiểm tra phiên với CSDL). Các cổng quản trị `1880` và `8081` đang mở trên máy chủ. |

### 3.3. Hướng phát triển
- Kết nối Node-RED với MariaDB để truy vấn dữ liệu thật thay cho dữ liệu gán cứng.
- Đưa các mật khẩu và khóa vào tệp `.env`, bật xác thực cho giao diện Node-RED và phpMyAdmin hoặc chỉ cho truy cập nội bộ.
- Bổ sung băm mật khẩu và phiên đăng nhập có thời hạn cho API đăng nhập.
- Triển khai lên máy chủ đám mây (VPS) để hệ thống chạy liên tục, không phụ thuộc máy cá nhân.

### 3.4. Kiến thức và kỹ năng rút ra
Qua bài tập lớn, bản thân đã nắm được cách đóng gói và điều phối nhiều dịch vụ bằng Docker Compose; cơ chế Virtual Host và Reverse Proxy của Nginx; cách đưa hệ thống nội bộ ra Internet an toàn bằng Cloudflare Tunnel; cách xây dựng API bằng Node-RED và gọi API từ JavaScript; đồng thời rèn kỹ năng đọc log container, truy vết và xử lý lỗi hệ thống.
