# Báo Cáo Bài Tập Lớn – Lập Trình Web

## Thông Tin Sinh Viên

- **Họ và tên:** Lê Đỗ Hoàng Thiện
- **Mã sinh viên:** K235480106068
- **Lớp:** K59KMT
- **Tên học phần:** Lập trình Web
- **Repository GitHub:** `https://github.com/Thien12389/BTL_Web_K235480106068_LeDoHoangThien`

> **Lời ngỏ gửi giảng viên:** Trong quá trình triển khai Bài tập lớn trên môi trường WSL 2, em đã dựng toàn bộ hệ thống bằng **Docker Compose** (Nginx, Node-RED, MariaDB, phpMyAdmin, Cloudflare Tunnel), cấu hình hai tên miền thật và xây dựng API `/api/tacke`. Báo cáo này trình bày lần lượt cách làm, các lỗi đã gặp và cách khắc phục, kèm ảnh minh chứng.

---

## Tổng Quan Kiến Trúc Hệ Thống

Hệ thống được triển khai theo mô hình đa dịch vụ sử dụng **Docker Compose** trên môi trường **WSL 2 (Ubuntu)**. Năm container cùng nằm trên mạng bridge `app_net`, gọi nhau bằng tên service. Chỉ Nginx và phpMyAdmin mở cổng ra máy host. Người dùng bên ngoài đi vào qua **Cloudflare Tunnel** (HTTPS), không cần IP tĩnh và không mở cổng router.

1. **`btl_nginx`** (`nginx:alpine`)**:** Đóng vai trò Reverse Proxy và máy chủ web tĩnh, phục vụ hai website bằng Virtual Host, đồng thời chuyển tiếp `/api/` sang Node-RED.
2. **`btl_nodered`** (`nodered/node-red:latest`)**:** Xử lý luồng nghiệp vụ backend và cung cấp API `GET /api/tacke`.
3. **`btl_mariadb`** (`mariadb:11`)**:** Lưu trữ dữ liệu quan hệ trong cơ sở dữ liệu `btl_web_db`.
4. **`btl_phpmyadmin`** (`phpmyadmin:latest`)**:** Giao diện quản trị cơ sở dữ liệu, truy cập tại `localhost:8081`.
5. **`btl_cloudflared`** (`cloudflare/cloudflared:latest`)**:** Thiết lập đường hầm (Tunnel) kết nối máy cá nhân ra Internet qua tên miền thật, có HTTPS.

```mermaid
flowchart LR
  U[Người dùng] -->|HTTPS| CF[Cloudflare Tunnel]
  CF --> NG[btl_nginx :80]
  NG --> W1[Website 1]
  NG --> W2[Website 2]
  NG -->|/api/| NR[btl_nodered :1880]
  NR --> DB[(btl_mariadb)]
  PMA[btl_phpmyadmin] --> DB
```

| Tên miền | Nội dung |
|---|---|
| `https://web1.le-do-hoang-thien.id.vn` | Website 1 + gọi API `/api/tacke` |
| `https://web2.le-do-hoang-thien.id.vn` | Website 2 – virtual host độc lập |
| `http://localhost:8080` | Kiểm tra cục bộ (mặc định vào Website 1) |
| `http://localhost:8081` | phpMyAdmin |

---

## Bài tập 1: Xây dựng hạ tầng máy chủ và triển khai đa tên miền (Multi-domain Hosting)

### 1.1. Thiết lập môi trường Linux (WSL)

Đề bài cho phép chọn Hyper-V, VirtualBox, VMware hoặc WSL. Em chọn **WSL 2** vì:

- WSL 2 chạy một nhân Linux thật trên nền ảo hóa nhẹ của Windows, tương thích đầy đủ với Docker.
- Khởi động trong vài giây, tốn ít RAM và ổ cứng hơn nhiều so với máy ảo truyền thống.
- Tích hợp sẵn với Windows Terminal, có thể truy cập file qua lại giữa Windows và Linux.
- Cổng mở trong WSL (ví dụ `8080`) được tự động chuyển tiếp, truy cập ngay bằng `localhost` trên trình duyệt Windows.

Cài đặt:

```powershell
# PowerShell (Run as Administrator)
wsl --install -d Ubuntu
# Khởi động lại máy, mở Ubuntu, tạo tài khoản người dùng Linux
```

Sau khi cài đặt, người dùng Linux là `hoang_thien`, máy chủ là `LAPTOP-A1FEUVTI`.

### 1.2. Cài đặt Docker và Docker Compose

```bash
# Cập nhật hệ thống
sudo apt update && sudo apt upgrade -y

# Cài Docker Engine và Docker Compose plugin bằng script chính thức
curl -fsSL https://get.docker.com | sudo sh

# Cho phép người dùng hiện tại chạy docker không cần sudo
sudo usermod -aG docker $USER
newgrp docker
```

Tạo thư mục dự án (tên chứa mã sinh viên và họ tên theo yêu cầu đề bài) cùng toàn bộ thư mục con chỉ bằng một lệnh, sau đó kiểm tra phiên bản:

```bash
mkdir -p ~/BTL_Web_K235480106068_LeDoHoangThien/{nginx/conf.d,sites/site1,sites/site2,nodered_data,mariadb_data,images}
cd ~/BTL_Web_K235480106068_LeDoHoangThien
docker --version && docker compose version
```

Kết quả: **Docker version 29.10.1** và **Docker Compose version v5.8.1**, môi trường đã sẵn sàng.

![Tạo thư mục dự án và kiểm tra phiên bản Docker](https://github.com/user-attachments/assets/cd6af04a-0ff4-4c9d-8334-9d8a24880908)

### 1.3. Tổ chức thư mục dự án

```text
BTL_Web_K235480106068_LeDoHoangThien/
├── docker-compose.yml          # khai báo toàn bộ 5 dịch vụ
├── .env                        # token Cloudflare, mật khẩu DB (KHÔNG đẩy lên GitHub)
├── .gitignore
├── nginx/
│   └── conf.d/
│       └── default.conf        # 2 virtual host + reverse proxy API
├── sites/
│   ├── site1/index.html        # Website 1 – có gọi API
│   └── site2/index.html        # Website 2 – virtual host độc lập
├── nodered_data/               # dữ liệu Node-RED (flows, node đã cài)
├── mariadb_data/               # dữ liệu MariaDB
├── images/                     # ảnh minh chứng
└── README.md                   # báo cáo
```

Nguyên tắc tổ chức:

- **Tách cấu hình khỏi dữ liệu:** cấu hình (`nginx/`, `sites/`) được quản lý bằng Git; dữ liệu sinh ra khi chạy (`mariadb_data/`) thì không.
- **Dữ liệu bền vững:** `nodered_data/` và `mariadb_data/` được gắn vào container dạng bind mount. Khi xóa và tạo lại container, flow Node-RED và dữ liệu MariaDB vẫn còn nguyên.
- **Bí mật tách riêng:** token và mật khẩu đặt trong `.env`, không xuất hiện trong mã nguồn.

### 1.4. Xây dựng tệp `docker-compose.yml`

Toàn bộ hạ tầng được mô tả trong một tệp duy nhất theo tư tưởng **Infrastructure as Code**: hạ tầng được ghi lại dưới dạng mã, có thể tái tạo chính xác trên máy bất kỳ chỉ bằng lệnh `docker compose up -d`.

```yaml
services:
  nginx:
    image: nginx:alpine
    container_name: btl_nginx
    ports:
      - "8080:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./sites:/usr/share/nginx/html:ro
    depends_on:
      - nodered
    restart: unless-stopped
    networks:
      - app_net

  nodered:
    image: nodered/node-red:latest
    container_name: btl_nodered
    volumes:
      - ./nodered_data:/data
    restart: unless-stopped
    networks:
      - app_net

  mariadb:
    image: mariadb:11
    container_name: btl_mariadb
    environment:
      MARIADB_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MARIADB_DATABASE: btl_web_db
    volumes:
      - ./mariadb_data:/var/lib/mysql
    restart: unless-stopped
    networks:
      - app_net

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: btl_phpmyadmin
    environment:
      PMA_HOST: mariadb
      PMA_PORT: 3306
    ports:
      - "8081:80"
    depends_on:
      - mariadb
    restart: unless-stopped
    networks:
      - app_net

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: btl_cloudflared
    command: tunnel --no-autoupdate run --token ${CLOUDFLARE_TUNNEL_TOKEN}
    depends_on:
      - nginx
    restart: unless-stopped
    networks:
      - app_net

networks:
  app_net:
    driver: bridge
```

Giải thích các quyết định thiết kế:

| Cấu hình | Ý nghĩa |
|---|---|
| `networks: app_net` | Các container dùng chung một mạng bridge. Docker cung cấp DNS nội bộ nên container gọi nhau bằng tên service (`nginx`, `nodered`, `mariadb`) thay vì địa chỉ IP vốn thay đổi mỗi lần khởi động |
| `ports` chỉ cho Nginx và phpMyAdmin | Node-RED và MariaDB không mở cổng ra ngoài, giảm bề mặt tấn công. Mọi truy cập vào API đều phải đi qua Nginx |
| `:ro` (read-only) | Nginx chỉ được đọc cấu hình và mã nguồn website, không thể ghi đè |
| `depends_on` | Xác định thứ tự khởi động: MariaDB trước phpMyAdmin, Node-RED trước Nginx, Nginx trước cloudflared |
| `restart: unless-stopped` | Container tự khởi động lại khi gặp sự cố hoặc khi Docker khởi động lại |
| `${...}` | Đọc giá trị từ tệp `.env`, không ghi cứng thông tin bí mật |
| `MARIADB_DATABASE` | MariaDB tự tạo cơ sở dữ liệu `btl_web_db` ở lần khởi động đầu tiên |

Tệp `.env` (không đẩy lên GitHub):

```env
CLOUDFLARE_TUNNEL_TOKEN=<token_lay_tu_cloudflare>
DB_ROOT_PASSWORD=<mat_khau_root>
```

Tệp `.gitignore`:

```gitignore
.env
mariadb_data/
```

### 1.5. Cấu hình Nginx Virtual Host

Một máy chủ Nginx chỉ lắng nghe trên một cổng `80`, nhưng vẫn phục vụ được nhiều website khác nhau. Khi gửi yêu cầu, trình duyệt luôn kèm header `Host` chứa tên miền đang truy cập. Nginx so khớp giá trị này với chỉ thị `server_name` của từng khối `server` để quyết định trả về website nào. Đây cũng chính là cách các nhà cung cấp hosting chia sẻ một máy chủ cho hàng nghìn website.

Tệp `nginx/conf.d/default.conf`:

```nginx
# ===================== WEBSITE 1 =====================
server {
    listen 80 default_server;
    server_name web1.le-do-hoang-thien.id.vn localhost;

    root  /usr/share/nginx/html/site1;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Reverse proxy API sang Node-RED (Bài tập 2)
    location /api/ {
        proxy_pass http://nodered:1880/api/;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# ===================== WEBSITE 2 =====================
server {
    listen 80;
    server_name web2.le-do-hoang-thien.id.vn;

    root  /usr/share/nginx/html/site2;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Giải thích:

- `default_server`: mọi yêu cầu không khớp tên miền nào (ví dụ `localhost:8080`) rơi vào Website 1. Nhờ vậy có thể kiểm tra nhanh trên máy cục bộ.
- Mỗi website có thư mục `root` riêng, hoàn toàn độc lập về nội dung.
- `try_files $uri $uri/ =404`: tìm đúng file được yêu cầu, không có thì trả lỗi 404 thay vì trả nhầm file khác.
- Khối `location /api/` dành cho Bài tập 2, giải thích chi tiết ở mục 2.5.

Kiểm tra cú pháp và tải lại cấu hình mà không làm gián đoạn dịch vụ:

```bash
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload
```

Kiểm tra Virtual Host ngay trên máy bằng cách giả lập header `Host`:

```bash
curl -H "Host: web1.le-do-hoang-thien.id.vn" http://localhost:8080
curl -H "Host: web2.le-do-hoang-thien.id.vn" http://localhost:8080
```

Hai lệnh trả về hai trang HTML khác nhau, chứng tỏ Virtual Host hoạt động đúng.

### 1.6. Xây dựng nội dung 2 website

Theo yêu cầu, cả 2 website đều hiển thị rõ: Họ và tên, Mã sinh viên, Lớp, Tên học phần.

**Website 2** – `sites/site2/index.html`, tạo bằng lệnh heredoc trong terminal:

```bash
cat << 'EOF' > sites/site2/index.html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Website 2 - Le Do Hoang Thien</title>
</head>
<body>
  <h1>WEBSITE 2 - VIRTUAL HOST DOC LAP</h1>
  <p><strong>Ho va ten:</strong> Le Do Hoang Thien</p>
  <p><strong>Ma sinh vien:</strong> K235480106068</p>
  <p><strong>Lop:</strong> K59KMT</p>
  <p><strong>Ten hoc phan:</strong> Lap trinh Web</p>
</body>
</html>
EOF
```

**Website 1** – `sites/site1/index.html` có cùng phần thông tin sinh viên, bổ sung khu vực gọi API. Mã nguồn đầy đủ được trình bày ở mục 2.6.

### 1.7. Khởi chạy hệ thống và xử lý sự cố

Lần chạy đầu tiên:

```bash
docker compose up -d && docker compose ps
```

Docker tải về đủ 5 image, tạo mạng `btl_web_k235480106068_ledohoangthien_app_net` và khởi tạo 5 container. Tuy nhiên xuất hiện cảnh báo:

```text
WARN[0000] The "CLOUDFLARE_TUNNEL_TOKEN" variable is not set. Defaulting to a blank string.
```

Container `btl_cloudflared` liên tục ở trạng thái **Restarting**, vì token rỗng nên không xác thực được với Cloudflare. Bốn container còn lại hoạt động bình thường.

![Tạo Website 2 và khởi chạy docker compose lần đầu](https://github.com/user-attachments/assets/bbf0e220-0e43-42e4-a402-475ea72d76f8)

**Khắc phục lỗi thiếu token.** Ghi token vào tệp `.env`, sau đó khởi động lại riêng dịch vụ `cloudflared`:

```bash
printf 'CLOUDFLARE_TUNNEL_TOKEN=%s\n' "<TOKEN_CUA_TUNNEL>" > .env
docker compose up -d btl_cloudflared     # lỗi: no such service: btl_cloudflared
docker compose up -d cloudflared         # đúng: dùng tên service
docker compose ps
```

Lần thử đầu báo `no such service: btl_cloudflared` vì đã dùng nhầm tên container thay cho tên service. Sửa lại thành `cloudflared` thì chạy thành công. Kết quả: cả 5 container đều ở trạng thái **Up**, Node-RED đạt trạng thái healthy.

![Nạp token và kiểm tra trạng thái 5 container](https://github.com/user-attachments/assets/2c92ebcb-26eb-437f-94b8-d1e03e9d8f87)

### 1.8. Cấu hình Cloudflare Tunnel

Máy tính cá nhân nằm sau router gia đình hoặc mạng di động, không có địa chỉ IP công cộng tĩnh và thường bị NAT nhiều lớp. Cách truyền thống (mở cổng trên router, trỏ DNS về IP) vừa phức tạp vừa kém an toàn.

**Cloudflare Tunnel** đảo ngược chiều kết nối: container `cloudflared` chủ động kết nối ra máy chủ Cloudflare và giữ đường hầm luôn mở. Khi có người truy cập tên miền, Cloudflare đẩy yêu cầu ngược vào đường hầm này. Lợi ích:

- Không cần IP tĩnh, không cần mở bất kỳ cổng nào trên router.
- Cloudflare tự cấp chứng chỉ HTTPS miễn phí cho tên miền.
- Địa chỉ IP thật của máy chủ được che giấu, được Cloudflare bảo vệ chống DDoS.

Các bước cấu hình:

1. Thêm tên miền `le-do-hoang-thien.id.vn` vào tài khoản Cloudflare, đổi nameserver tại nhà đăng ký tên miền sang nameserver Cloudflare cung cấp.
2. Vào **Networking → Tunnels → Create a tunnel**, chọn loại Cloudflared, đặt tên tunnel, chọn môi trường Docker để lấy token.
3. Đưa token vào tệp `.env` (đã làm ở mục 1.7).
4. Tại tab **Routes → Add route → Published application**, thêm 2 route:

| Subdomain | Domain | Service URL |
|---|---|---|
| `web1` | `le-do-hoang-thien.id.vn` | `http://nginx:80` |
| `web2` | `le-do-hoang-thien.id.vn` | `http://nginx:80` |

Lưu ý thiết kế:

- Cả 2 route trỏ vào cùng một Nginx. Việc phân biệt Website 1 hay Website 2 do Virtual Host đảm nhận dựa trên header `Host`.
- Service URL là `http://nginx:80` (tên service) chứ không phải `localhost`, vì đối với container `cloudflared` thì `localhost` là chính nó.
- Ô **Subdomain** chỉ nhập phần đầu (`web1`, `web2`). Nếu nhập cả tên miền sẽ tạo ra hostname lặp nhiều cấp, không có chứng chỉ HTTPS.

Kiểm tra kết nối tunnel:

```bash
docker compose logs --tail=15 cloudflared
```

Log cho thấy toàn bộ các bước kiểm tra đều **PASS**: phân giải DNS, kết nối UDP (QUIC) và TCP (HTTP/2) tới `region1` / `region2.v2.argotunnel.com`, kết nối tới Cloudflare API. Kết luận: **Environment is healthy**, giao thức chính là QUIC.

![Log cloudflared kết nối thành công tới Cloudflare](https://github.com/user-attachments/assets/f8cedd00-0f78-47f8-ba0a-349b3419b1f6)

![Cấu hình route trên Cloudflare Tunnel](https://github.com/user-attachments/assets/a911eb39-f3dd-469c-addc-7ab96843d555)

### 1.9. Kết quả vận hành qua tên miền thật

![Kết quả truy cập qua tên miền](https://github.com/user-attachments/assets/572a87ce-f2cc-44b4-8fa8-08c00d6b9e97)

**Website 1** – [https://web1.le-do-hoang-thien.id.vn](https://web1.le-do-hoang-thien.id.vn)

> **Cần thêm ảnh:** mở `https://web1.le-do-hoang-thien.id.vn` trên trình duyệt, kéo ảnh vào đây (xóa dòng này).

**Website 2** – [https://web2.le-do-hoang-thien.id.vn](https://web2.le-do-hoang-thien.id.vn)

> **Cần thêm ảnh:** mở `https://web2.le-do-hoang-thien.id.vn` trên trình duyệt, kéo ảnh vào đây (xóa dòng này).

Hai tên miền khác nhau cùng đi qua một tunnel, một Nginx nhưng hiển thị hai website khác nhau, chứng minh cơ chế Virtual Host và Cloudflare Tunnel hoạt động đúng như thiết kế.

### 1.10. Tổng kết và bài học kinh nghiệm (Bài tập 1)

Các lỗi kỹ thuật đã gặp và cách khắc phục:

| # | Hiện tượng | Nguyên nhân | Cách khắc phục |
|---|---|---|---|
| 1 | Cảnh báo `CLOUDFLARE_TUNNEL_TOKEN variable is not set`, container `btl_cloudflared` liên tục Restarting | Chạy `docker compose up` khi chưa tạo tệp `.env`, biến được thay bằng chuỗi rỗng nên cloudflared không xác thực được | Tạo `.env` chứa token, chạy lại `docker compose up -d cloudflared`, kiểm tra bằng `docker compose logs` |
| 2 | `no such service: btl_cloudflared` | Nhầm tên container (`container_name`) với tên service (khóa trong mục `services:`) | Lệnh `docker compose ...` dùng tên service (`cloudflared`); lệnh `docker ...` thuần mới dùng tên container |
| 3 | Hostname bị lặp thành `web1.le-do-hoang-thien.id.vn.le-do-hoang-thien.id.vn` | Nhập cả tên miền đầy đủ vào ô Subdomain, trong khi ô Domain đã chọn sẵn zone | Ô Subdomain chỉ nhập `web1`, `web2`. Hostname nhiều cấp cần chứng chỉ trả phí nên HTTPS sẽ lỗi |
| 4 | Truy cập tên miền báo lỗi `NXDOMAIN` | Tên miền chưa được thêm thành zone trên đúng tài khoản Cloudflare đang chứa tunnel nên không có bản ghi DNS | Thêm zone vào đúng tài khoản, đổi nameserver, chờ DNS cập nhật rồi tạo lại route |
| 5 | Tệp HTML tạo bằng heredoc bị lỗi (xuất hiện `EOFtml>`) | Dòng kết thúc `EOF` bị dính ký tự thừa | Dòng `EOF` phải đứng một mình, không có khoảng trắng hay ký tự khác |

Kiến thức rút ra:

- **Container hóa giúp hệ thống nhất quán.** Thay vì cài thủ công từng phần mềm và gặp xung đột phiên bản, mỗi dịch vụ chạy trong môi trường riêng đã được đóng gói sẵn. Tệp `docker-compose.yml` trở thành bản thiết kế hạ tầng có thể tái tạo ở bất kỳ đâu.
- **Tên service là địa chỉ, localhost là chính mình.** Trong mạng Docker, container gọi nhau bằng tên service. Hiểu điều này giúp tránh phần lớn lỗi kết nối giữa các dịch vụ.
- **Virtual Host** cho thấy một máy chủ có thể phục vụ nhiều website chỉ nhờ header `Host`, tiết kiệm tài nguyên mà vẫn đảm bảo tính độc lập.
- **Kết nối chiều ra an toàn hơn mở cổng chiều vào.** Cloudflare Tunnel cho phép công khai dịch vụ mà không lộ IP, không mở cổng, đồng thời có HTTPS miễn phí.
- **Bảo mật thông tin bí mật là thói quen bắt buộc.** Token tunnel có giá trị như mật khẩu: ai có token đều có thể giả mạo máy chủ. Token phải nằm trong `.env`, được đưa vào `.gitignore` và phải làm mới ngay nếu lỡ bị lộ.
- **Đọc log trước khi đoán.** Hầu hết sự cố đều được giải quyết nhanh nhờ `docker compose ps` và `docker compose logs` thay vì thử ngẫu nhiên.

---

## Bài tập 2: Xây dựng và tích hợp dịch vụ API

Bài tập 2 kế thừa toàn bộ hạ tầng đã dựng ở Bài tập 1, bổ sung tầng dữ liệu (MariaDB), tầng xử lý (Node-RED API) và tầng hiển thị (JavaScript trên Website 1), tạo thành một ứng dụng web 3 tầng hoàn chỉnh.

### 2.1. Phân tích yêu cầu và thiết kế API

Đặc tả endpoint:

| Thuộc tính | Giá trị |
|---|---|
| Phương thức | `GET` |
| Đường dẫn | `/api/tacke` |
| Địa chỉ công khai | `https://web1.le-do-hoang-thien.id.vn/api/tacke` |
| Định dạng phản hồi | `application/json; charset=utf-8` |
| Nguồn dữ liệu | Bảng `students` trong cơ sở dữ liệu `btl_web_db` |

Cấu trúc JSON phản hồi (bám theo mẫu của đề bài, bổ sung trường thống kê):

| Trường | Kiểu | Ý nghĩa |
|---|---|---|
| `ok` | số | `1` là thành công |
| `msg` | chuỗi | Thông điệp mô tả kết quả |
| `tong` | số | Tổng số tiền của tất cả sinh viên |
| `trung_binh` | số | Số tiền trung bình |
| `dssv` | mảng | Danh sách sinh viên, mỗi phần tử gồm `name` và `money` |

Chiến lược phát triển: API được xây dựng theo 2 giai đoạn.

1. **Giai đoạn 1:** API trả dữ liệu mẫu tạo sẵn trong Node-RED, để kiểm tra trước toàn bộ đường đi trình duyệt → Nginx → Node-RED → trình duyệt.
2. **Giai đoạn 2:** thay dữ liệu mẫu bằng dữ liệu thật từ MariaDB và bổ sung thuật toán xử lý.

Cách chia nhỏ này giúp khoanh vùng lỗi: nếu giai đoạn 1 chạy được mà giai đoạn 2 lỗi thì chắc chắn lỗi nằm ở phần kết nối cơ sở dữ liệu.

### 2.2. Xây dựng cơ sở dữ liệu trên MariaDB

phpMyAdmin được truy cập tại `http://localhost:8081`, kết nối tới máy chủ `mariadb:3306`. Cơ sở dữ liệu `btl_web_db` đã được tạo sẵn nhờ biến `MARIADB_DATABASE`. Tại tab SQL, thực hiện:

```sql
CREATE TABLE IF NOT EXISTS students (
    id    INT AUTO_INCREMENT PRIMARY KEY,
    name  VARCHAR(100) NOT NULL,
    money INT NOT NULL
);

INSERT INTO students (name, money) VALUES
    ('Le Do Hoang Thien', 100000),
    ('Sinh vien 2', 50000);
```

Thiết kế bảng `students`:

| Cột | Kiểu dữ liệu | Ràng buộc | Ý nghĩa |
|---|---|---|---|
| `id` | `INT` | `AUTO_INCREMENT PRIMARY KEY` | Khóa chính, tự tăng |
| `name` | `VARCHAR(100)` | `NOT NULL` | Tên sinh viên |
| `money` | `INT` | `NOT NULL` | Số tiền |

Kết quả: bảng được tạo thành công và 2 hàng dữ liệu được thêm vào. Câu lệnh `CREATE TABLE IF NOT EXISTS` giúp chạy lại nhiều lần mà không báo lỗi.

![Tạo bảng students và thêm dữ liệu bằng phpMyAdmin](https://github.com/user-attachments/assets/0dac2a09-a837-4d9a-84f8-28b4f05dab49)

### 2.3. Giai đoạn 1 – API với dữ liệu mẫu

Node-RED là công cụ lập trình theo luồng: mỗi chức năng là một node, dữ liệu (đối tượng `msg`) chảy qua các node theo dây nối. Truy cập Node-RED qua giao diện quản trị, kéo thả 3 node:

```text
[http in: GET /api/tacke]  →  [function 1]  →  [http response]
```

Node **function 1** (giai đoạn 1) – tạo dữ liệu mẫu:

```javascript
msg.payload = {
    ok: 1,
    msg: "Lay du lieu thanh cong tu Node-RED",
    dssv: [
        { name: "Le Do Hoang Thien", money: 100000 },
        { name: "Sinh vien 2", money: 50000 }
    ]
};
return msg;
```

![Giai đoạn 1 - Flow Node-RED với dữ liệu mẫu](https://github.com/user-attachments/assets/c41a4782-2d2b-4701-b8df-46d1769eb9d0)

Kết quả: Website 1 gọi API thành công, hiển thị thông điệp `Lay du lieu thanh cong tu Node-RED`. Như vậy đường đi của API và mã frontend đã đúng.

![Giai đoạn 1 - Website 1 lấy dữ liệu mẫu từ Node-RED](https://github.com/user-attachments/assets/f5f62723-7eac-47e6-8ce5-ef9259bad1bc)

### 2.4. Giai đoạn 2 – API kết nối MariaDB và thuật toán xử lý

Cài node `node-red-node-mysql` qua **Menu → Manage palette → Install**, sau đó tạo cấu hình kết nối:

| Thuộc tính | Giá trị |
|---|---|
| Host | `mariadb` (tên service, không phải `localhost`) |
| Port | `3306` |
| Database | `btl_web_db` |
| User / Password | tài khoản MariaDB |

Luồng xử lý hoàn chỉnh:

```text
[http in]        →  [function 1]      →  [mysql]       →  [function 2]          →  [http response]
GET /api/tacke      tạo câu truy vấn      btl_web_db       thuật toán xử lý         trả JSON
                                                           + định dạng JSON
```

Node **function 1** – tạo câu truy vấn:

```javascript
msg.topic = "SELECT name, money FROM students";
return msg;
```

Node **mysql** đọc câu lệnh SQL trong `msg.topic`, thực thi trên MariaDB và trả về kết quả dạng mảng trong `msg.payload`. Trạng thái OK màu xanh dưới node cho biết kết nối cơ sở dữ liệu thành công.

Node **function 2** – thuật toán xử lý dữ liệu (tự thiết kế). Thuật toán gồm 3 bước:

1. **Chuẩn hóa:** đảm bảo trường `money` luôn là kiểu số.
2. **Sắp xếp:** sắp xếp danh sách sinh viên theo số tiền giảm dần.
3. **Thống kê:** tính tổng số tiền và số tiền trung bình.

```javascript
const rows = Array.isArray(msg.payload) ? msg.payload : [];

// Bước 1 + 2: Chuẩn hóa và sắp xếp giảm dần theo money
const dssv = rows
    .map(r => ({ name: r.name, money: Number(r.money) }))
    .sort((a, b) => b.money - a.money);

// Bước 3: Thống kê
const tong = dssv.reduce((s, sv) => s + sv.money, 0);
const trungBinh = dssv.length ? Math.round(tong / dssv.length) : 0;

msg.payload = {
    ok: 1,
    msg: "Lay du lieu thanh cong tu MariaDB",
    tong: tong,
    trung_binh: trungBinh,
    dssv: dssv
};
msg.headers = { "Content-Type": "application/json; charset=utf-8" };
return msg;
```

Node **http response** gửi `msg.payload` về cho client kèm mã trạng thái `200`.

![Giai đoạn 2 - Flow Node-RED kết nối MariaDB](https://github.com/user-attachments/assets/d50df62d-deb6-4bdf-b494-aa0bc0ea3f33)

![Cấu hình node trong flow Node-RED](https://github.com/user-attachments/assets/6d9a5700-3d25-4f87-8f8a-f954584836b4)

Dữ liệu JSON phản hồi:

```json
{
  "ok": 1,
  "msg": "Lay du lieu thanh cong tu MariaDB",
  "tong": 150000,
  "trung_binh": 75000,
  "dssv": [
    { "name": "Le Do Hoang Thien", "money": 100000 },
    { "name": "Sinh vien 2", "money": 50000 }
  ]
}
```

> **Cần thêm ảnh:** mở `https://web1.le-do-hoang-thien.id.vn/api/tacke` để thấy JSON, kéo ảnh vào đây (xóa dòng này).

### 2.5. Định tuyến API qua Nginx Reverse Proxy

Trong server block của Website 1 (xem đầy đủ ở mục 1.5):

```nginx
location /api/ {
    proxy_pass http://nodered:1880/api/;
    proxy_http_version 1.1;
    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Cách hoạt động:

- Mọi yêu cầu có đường dẫn bắt đầu bằng `/api/` được Nginx chuyển tiếp sang Node-RED trong mạng nội bộ; các yêu cầu khác được phục vụ file tĩnh như bình thường.
- Dấu `/` ở cuối cả `location /api/` và `proxy_pass .../api/` giúp đường dẫn được ánh xạ chính xác: `/api/tacke` → `http://nodered:1880/api/tacke`.
- Các header `X-Real-IP`, `X-Forwarded-For` giúp backend biết địa chỉ thật của người dùng thay vì địa chỉ của Nginx; `X-Forwarded-Proto` cho backend biết người dùng đang dùng HTTPS.

Vì sao giải pháp này tránh được lỗi bảo mật trình duyệt?

| Lỗi | Nguyên nhân thường gặp | Cách Reverse Proxy giải quyết |
|---|---|---|
| CORS | Trang ở `https://web1...` gọi API ở một origin khác (ví dụ `http://localhost:1880`), trình duyệt chặn vì khác nguồn | Trang và API cùng một origin. JavaScript chỉ gọi đường dẫn tương đối `/api/tacke` nên không phát sinh CORS, không cần thêm header `Access-Control-Allow-Origin` |
| Mixed Content | Trang tải qua HTTPS nhưng gọi API qua HTTP, trình duyệt chặn để bảo vệ người dùng | Trình duyệt chỉ giao tiếp HTTPS với Cloudflare. Đoạn HTTP chỉ diễn ra trong mạng Docker, trình duyệt không nhìn thấy |
| Lộ cổng dịch vụ | Phải mở cổng `1880` ra ngoài để frontend gọi được, lộ cả giao diện quản trị Node-RED | Node-RED không mở cổng ra ngoài, chỉ đường dẫn `/api/` được công khai qua Nginx |

### 2.6. Tích hợp Frontend bằng JavaScript `fetch`

Mã nguồn đầy đủ `sites/site1/index.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Website 1 - Le Do Hoang Thien</title>
</head>
<body>
  <h1>WEBSITE 1 - MULTI-DOMAIN AND API CLIENT</h1>
  <p><strong>Ho va ten:</strong> Le Do Hoang Thien</p>
  <p><strong>Ma sinh vien:</strong> K235480106068</p>
  <p><strong>Lop:</strong> K59KMT</p>
  <p><strong>Ten hoc phan:</strong> Lap trinh Web</p>
  <hr />
  <h2>Du lieu tu Node-RED API (/api/tacke)</h2>
  <button id="btnLoad">Tai du lieu</button>
  <p id="status"></p>
  <table id="tbl" border="1" cellpadding="6"></table>
  <script>
    async function loadData() {
      const status = document.getElementById("status");
      const tbl = document.getElementById("tbl");
      status.textContent = "Dang tai...";
      tbl.innerHTML = "";
      try {
        // Đường dẫn tương đối -> cùng origin, không lỗi CORS / Mixed Content
        const res = await fetch("/api/tacke");
        if (!res.ok) throw new Error("HTTP " + res.status);
        const data = await res.json();
        status.textContent = "ok: " + data.ok + ", msg: " + data.msg;
        let html = "<tr><th>STT</th><th>Name</th><th>Money</th></tr>";
        data.dssv.forEach((sv, i) => {
          html += `<tr><td>${i + 1}</td><td>${sv.name}</td><td>${sv.money}</td></tr>`;
        });
        tbl.innerHTML = html;
      } catch (err) {
        status.textContent = "Loi: " + err.message;
      }
    }
    document.getElementById("btnLoad").addEventListener("click", loadData);
  </script>
</body>
</html>
```

Giải thích mã JavaScript:

| Thành phần | Vai trò |
|---|---|
| `fetch("/api/tacke")` | Gửi yêu cầu HTTP bất đồng bộ tới API bằng đường dẫn tương đối |
| `async` / `await` | Viết mã bất đồng bộ theo kiểu tuần tự, dễ đọc hơn so với lồng nhiều callback |
| `if (!res.ok)` | Bắt các lỗi HTTP (404, 502...) trước khi phân tích JSON |
| `res.json()` | Chuyển chuỗi JSON nhận được thành đối tượng JavaScript |
| `data.dssv.forEach` | Duyệt danh sách sinh viên, dựng từng hàng của bảng |
| `try` / `catch` | Khi API lỗi, người dùng vẫn nhìn thấy thông báo rõ ràng thay vì trang trắng |
| `addEventListener` | Gắn hàm tải dữ liệu vào sự kiện bấm nút, không viết JavaScript lẫn trong HTML |

Toàn bộ dữ liệu được chèn vào trang mà không cần tải lại trang, đúng với mô hình giao tiếp bất đồng bộ (AJAX) của web hiện đại.

### 2.7. Kết quả vận hành

Bấm nút **Tai du lieu**, trang hiển thị trạng thái `ok` cùng thông điệp `Lay du lieu thanh cong tu MariaDB` và bảng danh sách sinh viên. Dữ liệu trùng khớp hoàn toàn với dữ liệu đã thêm vào MariaDB ở mục 2.2. Frontend không phải sửa dòng nào khi chuyển từ giai đoạn 1 sang giai đoạn 2, cho thấy lợi ích của việc tách tầng qua API.

> **Cần thêm ảnh:** Website 1 hiển thị `tu MariaDB` (khoảng 4:17). Xóa dòng này và kéo ảnh vào đây.

> **Cần thêm ảnh:** mở `https://web1.le-do-hoang-thien.id.vn`, bấm **Tai du lieu**. Xóa dòng này và kéo ảnh vào đây.

### 2.8. Kiểm thử hệ thống

Hệ thống được kiểm thử từ trong ra ngoài, mỗi bước kiểm tra một lớp, để khi có lỗi có thể xác định ngay lớp nào gây ra:

| Bước | Lệnh / thao tác | Lớp được kiểm tra | Kết quả mong đợi |
|---|---|---|---|
| 1 | Chạy `SELECT * FROM students;` trong phpMyAdmin | Cơ sở dữ liệu | Có 2 bản ghi |
| 2 | `docker compose exec nginx wget -qO- http://nodered:1880/api/tacke` | Node-RED + MariaDB | Trả về JSON |
| 3 | `curl http://localhost:8080/api/tacke` | Nginx Reverse Proxy | Trả về JSON giống bước 2 |
| 4 | `curl https://web1.le-do-hoang-thien.id.vn/api/tacke` | Cloudflare Tunnel | Trả về JSON qua HTTPS |
| 5 | Mở Website 1 trên trình duyệt, bấm **Tai du lieu** | Frontend | Bảng hiển thị đúng dữ liệu, không có lỗi trong Console (F12) |

### 2.9. Tổng kết và bài học kinh nghiệm (Bài tập 2)

Các lỗi kỹ thuật đã gặp và cách khắc phục:

| # | Hiện tượng | Nguyên nhân | Cách khắc phục |
|---|---|---|---|
| 1 | Không tìm thấy node mysql trong bảng node | Bản Node-RED mặc định không kèm node kết nối cơ sở dữ liệu | Cài `node-red-node-mysql` qua Manage palette |
| 2 | Node mysql báo lỗi kết nối, không lấy được dữ liệu | Khai báo Host là `localhost`; bên trong container Node-RED, `localhost` trỏ về chính nó | Đổi Host thành tên service `mariadb` |
| 3 | Frontend gọi thẳng `http://localhost:1880/api/tacke` bị chặn khi truy cập qua tên miền | Khác origin (CORS) và gọi HTTP từ trang HTTPS (Mixed Content); máy người dùng cũng không có `localhost:1880` | Gọi đường dẫn tương đối `/api/tacke`, để Nginx chuyển tiếp bằng `location /api/` + `proxy_pass` |
| 4 | Trả về lỗi 404 dù flow đúng | Đường dẫn không đồng bộ giữa http in, `proxy_pass` và `fetch` (thiếu hoặc thừa dấu `/`) | Thống nhất một đường dẫn `/api/tacke`; giữ dấu `/` ở cuối cả `location` và `proxy_pass` |
| 5 | Sửa flow nhưng API vẫn trả dữ liệu cũ | Quên bấm Deploy sau khi sửa | Bấm Deploy sau mỗi lần sửa, kiểm tra lại bằng `curl` |
| 6 | API trả về mảng thô thay vì cấu trúc `ok` / `msg` / `dssv` | Nối thẳng node mysql vào http response | Bổ sung node function 2 để xử lý và định dạng JSON đúng đặc tả |

Kiến thức rút ra:

- **Kiến trúc 3 tầng** (hiển thị – xử lý – dữ liệu) giúp mỗi tầng có trách nhiệm riêng. Frontend không truy cập trực tiếp cơ sở dữ liệu, mọi dữ liệu đều đi qua API. Điều này tăng tính bảo mật và cho phép thay đổi từng tầng mà không ảnh hưởng tầng khác, như việc đổi nguồn dữ liệu ở giai đoạn 2 mà không sửa frontend.
- **Thống nhất hợp đồng API từ đầu.** Khi cấu trúc JSON (`ok`, `msg`, `dssv`) được thống nhất, frontend và backend có thể phát triển độc lập.
- **Phát triển theo từng giai đoạn nhỏ.** Làm chạy được phiên bản đơn giản nhất trước (dữ liệu mẫu), sau đó mới thêm phần phức tạp (cơ sở dữ liệu, thuật toán). Mỗi bước nhỏ đều có thể kiểm chứng.
- **Node-RED** cho phép xây dựng API rất nhanh và trực quan, phù hợp cho tạo mẫu và hệ thống IoT, nhưng vẫn đủ linh hoạt để viết logic phức tạp bằng JavaScript trong node function.
- **Reverse Proxy** là kỹ thuật cốt lõi khi triển khai thực tế: một cổng vào duy nhất, che giấu dịch vụ nội bộ, giải quyết triệt để CORS và Mixed Content mà không phải nới lỏng chính sách bảo mật của trình duyệt.
- **Kiểm thử từ trong ra ngoài** giúp khoanh vùng lỗi nhanh hơn rất nhiều so với chỉ nhìn kết quả cuối cùng trên trình duyệt.

---

## Kết luận chung

Qua bài tập lớn, em đã tự tay xây dựng một hệ thống web hoàn chỉnh từ con số không: từ môi trường Linux, hạ tầng container, máy chủ web đa tên miền, cơ sở dữ liệu, API backend cho tới giao diện người dùng, và cuối cùng đưa toàn bộ lên Internet bằng tên miền thật.

Kết quả đạt được so với yêu cầu đề bài:

| Yêu cầu | Kết quả |
|---|---|
| Môi trường Linux ảo hóa | WSL 2 – Ubuntu |
| Docker và Docker Compose | Docker 29.10.1, Compose v5.8.1 |
| 5 dịch vụ chạy bằng `docker-compose.yml` | `nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared` đều Up |
| 02 website với 02 tên miền | `web1` và `web2.le-do-hoang-thien.id.vn` qua Virtual Host |
| Cloudflare Tunnel, tên miền thật | Tunnel kết nối thành công, Environment is healthy |
| API bằng Node-RED với thuật toán tự thiết kế | `/api/tacke`: sắp xếp và thống kê dữ liệu từ MariaDB |
| Reverse Proxy, không lỗi CORS / Mixed Content | `location /api/` + `proxy_pass`, gọi bằng đường dẫn tương đối |
| Frontend gọi API bằng `fetch` | Website 1 hiển thị dữ liệu dạng bảng |
| Thông tin sinh viên trên cả 2 website | Có đầy đủ họ tên, mã sinh viên, lớp, học phần |

Những điều đúc kết lớn nhất:

1. **Hiểu luồng đi của dữ liệu quan trọng hơn thuộc lệnh.** Khi nắm rõ một yêu cầu đi qua Cloudflare → tunnel → Nginx → Node-RED → MariaDB như thế nào, việc tìm lỗi trở nên có phương pháp thay vì phỏng đoán.
2. **Tên service là địa chỉ, localhost là chính mình.** Đây là nguồn gốc của nhiều lỗi kết nối nhất khi làm việc với Docker.
3. **Bảo mật là thói quen, không phải bước cuối cùng.** Không mở cổng thừa, tách thông tin bí mật ra `.env`, không đẩy token lên kho mã công khai.
4. **Log và công cụ kiểm tra là người bạn tốt nhất.** `docker compose ps`, `docker compose logs`, `curl`, tab Debug của Node-RED và Console của trình duyệt đã giúp giải quyết hầu hết sự cố.
5. **Làm từng bước nhỏ, kiểm chứng từng bước.** Cả hai bài tập đều cho thấy chia nhỏ công việc giúp phát hiện và sửa lỗi nhanh hơn.
6. **Hạ tầng dưới dạng mã giúp làm lại dễ dàng.** Chỉ với thư mục dự án và lệnh `docker compose up -d`, toàn bộ hệ thống có thể được dựng lại trên bất kỳ máy nào trong vài phút.

**Hướng phát triển:** bổ sung các API thêm, sửa, xóa dữ liệu (đầy đủ CRUD), xác thực người dùng cho API, làm đẹp giao diện bằng CSS, giới hạn truy cập phpMyAdmin bằng Cloudflare Access và tự động hóa triển khai bằng GitHub Actions.
