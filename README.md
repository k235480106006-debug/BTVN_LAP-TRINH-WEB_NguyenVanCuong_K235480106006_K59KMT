|Thông tin sinh viên thực hiện|Chi tiết|
|-|-|
|**Họ và tên sinh viên**|**Nguyễn Văn Cương**|
|**Mã sinh viên**|**K235480106006**|
|**Lớp**|**K59KMT**|
|**Tên học phần**|**Lập Trình Web**|
|**Tên miền triển khai**|`phongtronguyenvancuong.online`|
|**Website 1 (Tích hợp API)**|https://web1.phongtronguyenvancuong.online|
|**Website 2 (Hồ sơ kỹ thuật)**|https://web2.phongtronguyenvancuong.online|
|**Kho lưu trữ GitHub**|https://github.com/k235480106006-debug/BTVN_LAP-TRINH-WEB_NguyenVanCuong_K235480106006_K59KMT

<br><br>

*Thái Nguyên, ngày 04 tháng 12 năm 2026*

</div>

\---

## MỤC LỤC

* [BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN (MULTI-DOMAIN HOSTING)](#bài-tập-1-xây-dựng-hạ-tầng-máy-chủ-và-triển-khai-đa-tên-miền-multi-domain-hosting)

  * [1.1. Kiến trúc tổng thể hệ thống](#11-kiến-trúc-tổng-thể-hệ-thống)
  * [1.2. Thiết lập môi trường Linux (WSL2 Ubuntu) và Docker](#12-thiết-lập-môi-trường-linux-wsl2-ubuntu-và-docker)
  * [1.3. Cấu hình Cloudflare Tunnel \& DNS đa tên miền](#13-cấu-hình-cloudflare-tunnel--dns-đa-tên-miền)
  * [1.4. Triển khai hệ thống Microservices bằng Docker Compose](#14-triển-khai-hệ-thống-microservices-bằng-docker-compose)
  * [1.5. Cấu hình Nginx Reverse Proxy / Virtual Host và kiểm thử Website 2](#15-cấu-hình-nginx-reverse-proxy--virtual-host-và-kiểm-thử-website-2)
  * [1.6. Tổng kết và bài học kinh nghiệm (Bài tập 1)](#16-tổng-kết-và-bài-học-kinh-nghiệm-bài-tập-1)
* [BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ RESTFUL API](#bài-tập-2-xây-dựng-và-tích-hợp-dịch-vụ-restful-api)

  * [2.1. Thiết kế Backend RESTful API trên Node-RED](#21-thiết-kế-backend-restful-api-trên-node-red)
  * [2.2. Định tuyến API qua Nginx Reverse Proxy](#22-định-tuyến-api-qua-nginx-reverse-proxy)
  * [2.3. Lập trình Frontend HTML/CSS/JavaScript tích hợp Fetch API](#23-lập-trình-frontend-htmlcssjavascript-tích-hợp-fetch-api)
  * [2.4. Kết quả vận hành thực tế trên Website 1](#24-kết-quả-vận-hành-thực-tế-trên-website-1)
  * [2.5. Tổng kết và bài học kinh nghiệm (Bài tập 2)](#25-tổng-kết-và-bài-học-kinh-nghiệm-bài-tập-2)

\---

## BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN (MULTI-DOMAIN HOSTING)

### 1.1. Kiến trúc tổng thể hệ thống

Hệ thống được triển khai theo mô hình Microservices đóng gói trong các container Docker độc lập, giao tiếp với nhau qua mạng nội bộ riêng biệt (`webnet`) trên nền tảng hệ điều hành Linux (Ubuntu chạy trên WSL2):

1. **Cloudflare Tunnel (`cuong\\\_cloudflared`):** Tạo đường hầm mã hóa HTTPS ra mạng Internet công khai cho hai tên miền phụ `web1.phongtronguyenvancuong.online` và `web2.phongtronguyenvancuong.online` mà không cần mở cổng (Port Forwarding) trên bộ định tuyến mạng.
2. **Nginx Reverse Proxy (`cuong\\\_nginx`):** Tiếp nhận toàn bộ lưu lượng HTTP từ đường hầm Cloudflare, phân tách lưu lượng dựa trên tên miền (`Virtual Host`) để phục vụ 02 website độc lập, đồng thời chuyển tiếp các yêu cầu có tiền tố `/api/` sang dịch vụ Node-RED.
3. **Node-RED (`cuong\\\_nodered`):** Đóng vai trò Backend xử lý các luồng RESTful API và trả về dữ liệu định dạng JSON.
4. **MariaDB (`cuong\\\_mariadb`) \& phpMyAdmin (`cuong\\\_phpmyadmin`):** Hệ quản trị cơ sở dữ liệu quan hệ phục vụ lưu trữ dữ liệu và giao diện quản trị trực quan qua trình duyệt tại cổng `8081`.

Cấu trúc thư mục gốc của dự án tuân thủ quy chuẩn định danh sinh viên:

```text
BTL\\\_Web\\\_NguyenVanCuong\\\_K235480106006/
├── docker-compose.yml          # Tệp điều phối 05 dịch vụ Microservices
├── .env                        # Tệp lưu trữ biến môi trường (mật khẩu DB, Token Cloudflare)
├── .env.example                # Tệp mẫu biến môi trường công khai trên GitHub
├── .gitignore                  # Loại trừ tệp .env chứa thông tin nhạy cảm
├── README.md                   # Tài liệu báo cáo chi tiết bài tập lớn
├── images/                     # Thư mục lưu trữ 08 ảnh chụp màn hình minh chứng
├── nginx/
│   └── conf.d/
│       └── default.conf        # Cấu hình Virtual Host và Reverse Proxy
└── sites/
    ├── site1/
    │   └── index.html          # Giao diện Website 1 (Tích hợp gọi RESTful API)
    └── site2/
        └── index.html          # Giao diện Website 2 (Hồ sơ kỹ thuật hệ thống)
```

\---

### 1.2. Thiết lập môi trường Linux (WSL2 Ubuntu) và Docker

#### Bước 1: Cài đặt WSL2 và Ubuntu trên Windows 11

Mở Windows PowerShell với quyền quản trị viên (*Run as Administrator*) và thực thi lệnh kích hoạt WSL2 cùng bản phân phối Ubuntu:

```powershell
wsl --install -d Ubuntu
```
<img width="949" height="218" alt="1d852a82-56b8-4a63-abf5-14f27e9ac79b" src="https://github.com/user-attachments/assets/bd241df0-a023-46eb-b463-7ef805dbe8fa" />

Sau khi khởi động Ubuntu và khởi tạo tài khoản quản trị (`cuong`), tiến hành cập nhật chỉ mục gói phần mềm của hệ điều hành:

```bash
sudo apt update \\\&\\\& sudo apt install -y curl git
```


#### Bước 2: Cài đặt Docker Engine và Docker Compose

Sử dụng kịch bản cài đặt chính thức từ Docker và cấp quyền cho người dùng hiện tại thực thi lệnh Docker mà không cần `sudo`:

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
newgrp docker
```

Kiểm tra phiên bản hệ điều hành Ubuntu, Docker Engine và Docker Compose sau khi cài đặt hoàn tất:

```bash
lsb\\\_release -a \\\&\\\& docker --version \\\&\\\& docker compose version
```

<img width="527" height="260" alt="Screenshot 2026-12-03 205100" src="https://github.com/user-attachments/assets/d6b48a74-9bf4-45c7-9202-4c527c801151" />


\---

### 1.3. Cấu hình Cloudflare Tunnel \& DNS đa tên miền

1. Đăng ký và trỏ máy chủ tên miền (Nameserver) của tên miền chính **`phongtronguyenvancuong.online`** về hệ thống quản lý DNS của Cloudflare cho đến khi trạng thái tên miền chuyển sang **Active**.
2. Truy cập bảng điều khiển **Cloudflare Zero Trust → Networking → Tunnels**, khởi tạo đường hầm mới mang tên **`phongtronguyenvancuong`**.
3. Trong mục **Public Hostname**, cấu hình đồng thời 02 tên miền phụ cùng trỏ tới địa chỉ nội bộ của container Nginx (`http://nginx:80`):

   * **Tên miền phụ 1:** `web1.phongtronguyenvancuong.online` $\\rightarrow$ Service: `HTTP://nginx:80`
   * **Tên miền phụ 2:** `web2.phongtronguyenvancuong.online` $\\rightarrow$ Service: `HTTP://nginx:80`
4. Hệ thống DNS của Cloudflare tự động sinh 02 bản ghi `CNAME` tương ứng cho `web1` và `web2` trỏ về địa chỉ Tunnel UUID (`<tunnel-id>.cfargotunnel.com`) với chế độ Proxy (đám mây cam) được bật sẵn để cung cấp chứng chỉ SSL/TLS tự động.

<img width="955" height="140" alt="Screenshot 2026-12-03 211148" src="https://github.com/user-attachments/assets/57c33a76-1d29-4a21-b81f-30fffa197606" />



\---

### 1.4. Triển khai hệ thống Microservices bằng Docker Compose

Khởi tạo tệp `.env` lưu trữ thông tin cấu hình bảo mật (được loại trừ khỏi Git thông qua `.gitignore`):

```env
DB\\\_PASS=CuongK59@2026
CF\\\_TUNNEL\\\_TOKEN=<chuoi\\\_token\\\_xac\\\_thuc\\\_cloudflare\\\_tunnel>
```

Biên soạn tệp `docker-compose.yml` để khởi chạy đồng thời 05 dịch vụ (`nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`) trên mạng nội bộ `webnet`:

```yaml
services:
  nginx:
    image: nginx:alpine
    container\\\_name: cuong\\\_nginx
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./sites:/usr/share/nginx/html:ro
    depends\\\_on:
      - nodered
    networks: \\\[webnet]

  nodered:
    image: nodered/node-red:latest
    container\\\_name: cuong\\\_nodered
    ports:
      - "1880:1880"
    volumes:
      - nodered\\\_data:/data
    networks: \\\[webnet]

  mariadb:
    image: mariadb:lts
    container\\\_name: cuong\\\_mariadb
    environment:
      MARIADB\\\_ROOT\\\_PASSWORD: ${DB\\\_PASS}
      MARIADB\\\_DATABASE: btl\\\_web\\\_cuong
    volumes:
      - mariadb\\\_data:/var/lib/mysql
    networks: \\\[webnet]

  phpmyadmin:
    image: phpmyadmin:latest
    container\\\_name: cuong\\\_phpmyadmin
    ports:
      - "8081:80"
    environment:
      PMA\\\_HOST: mariadb
    depends\\\_on:
      - mariadb
    networks: \\\[webnet]

  cloudflared:
    image: cloudflare/cloudflared:latest
    container\\\_name: cuong\\\_cloudflared
    command: tunnel --no-autoupdate run --token ${CF\\\_TUNNEL\\\_TOKEN}
    depends\\\_on:
      - nginx
    networks: \\\[webnet]

networks:
  webnet:

volumes:
  nodered\\\_data:
  mariadb\\\_data:
```

Thực thi lệnh khởi chạy toàn bộ cụm dịch vụ ở chế độ chạy nền và kiểm tra trạng thái hoạt động:

```bash
docker compose up -d
docker compose ps
```

Kết quả xác nhận cả 05 container đều đạt trạng thái `Up` và kết nối thông suốt với nhau:

<img width="895" height="209" alt="Screenshot 2026-12-03 211332" src="https://github.com/user-attachments/assets/964dd678-fbbc-44b4-aab0-92659122cc42" />

<img width="1273" height="469" alt="Screenshot 2026-12-03 213957" src="https://github.com/user-attachments/assets/bb0b7c40-50aa-488f-9758-da7bfa87a309" />



\---

### 1.5. Cấu hình Nginx Reverse Proxy / Virtual Host và kiểm thử Website 2

Tệp cấu hình `nginx/conf.d/default.conf` định nghĩa 02 khối `server` (Virtual Host) độc lập phân biệt theo trường `server\\\_name`:

```nginx
server {
    listen 80;
    server\\\_name web1.phongtronguyenvancuong.online;

    root /usr/share/nginx/html/site1;
    index index.html;

    location / {
        try\\\_files $uri $uri/ =404;
    }

    location /api/ {
        proxy\\\_pass http://nodered:1880/api/;
        proxy\\\_set\\\_header Host $host;
        proxy\\\_set\\\_header X-Real-IP $remote\\\_addr;
        proxy\\\_set\\\_header X-Forwarded-For $proxy\\\_add\\\_x\\\_forwarded\\\_for;
        proxy\\\_set\\\_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server\\\_name web2.phongtronguyenvancuong.online;

    root /usr/share/nginx/html/site2;
    index index.html;

    location / {
        try\\\_files $uri $uri/ =404;
    }
}
```

Mã nguồn trang chủ của Website 2 (`sites/site2/index.html`) hiển thị đầy đủ thông tin định danh sinh viên thực hiện cùng sơ đồ kiến trúc các dịch vụ đang vận hành:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Web 2 - Kiến trúc Microservices | Nguyễn Văn Cương</title>
  <style>
    \\\* { box-sizing: border-box; }
    body { margin: 0; font-family: system-ui, -apple-system, sans-serif; font-size: 16px; line-height: 1.5; color: #0f172a; background: #f0fdf4; padding: 24px 16px; }
    .container { max-width: 880px; margin: 0 auto; }
    .banner { background: #065f46; color: #fff; border-radius: 10px; padding: 24px; margin-bottom: 20px; }
    .banner h1 { margin: 0 0 8px; font-size: 1.4rem; }
    .banner p { margin: 0; color: #d1fae5; }
    .card { background: #fff; border: 1px solid #a7f3d0; border-radius: 10px; padding: 20px 24px; margin-bottom: 20px; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 12px; }
    .box { background: #ecfdf5; padding: 12px 14px; border-radius: 8px; }
    .box span { display: block; font-size: 0.85rem; color: #047857; }
  </style>
</head>
<body>
  <main class="container">
    <header class="banner">
      <h1>WEBSITE 2 — HỒ SƠ KỸ THUẬT \\\&amp; KIẾN TRÚC TRIỂN KHAI</h1>
      <p>Vận hành độc lập trên Virtual Host thứ hai qua Nginx Reverse Proxy \\\&amp; Cloudflare Tunnel</p>
    </header>
    <section class="card">
      <h2>Thông tin sinh viên thực hiện</h2>
      <div class="grid">
        <div class="box"><span>Họ và tên</span><strong>Nguyễn Văn Cương</strong></div>
        <div class="box"><span>Mã sinh viên</span><strong>K235480106006</strong></div>
        <div class="box"><span>Lớp</span><strong>K59KMT</strong></div>
        <div class="box"><span>Tên học phần</span><strong>Lập Trình Web</strong></div>
      </div>
    </section>
  </main>
</body>
</html>
```

Kiểm thử truy cập thực tế trên trình duyệt tại địa chỉ `https://web2.phongtronguyenvancuong.online` cho thấy chứng chỉ bảo mật HTTPS hoạt động hợp lệ và hiển thị chính xác nội dung của Virtual Host thứ hai:

<img width="1274" height="767" alt="Screenshot 2026-12-03 213212" src="https://github.com/user-attachments/assets/e9a40537-e76d-4eb1-8597-07e1ad5383c6" />

<img width="1274" height="599" alt="Screenshot 2026-12-03 213312" src="https://github.com/user-attachments/assets/44cba61c-5b42-49f6-96b0-60a3e89e828d" />


<img width="1276" height="735" alt="Screenshot 2026-12-03 213627" src="https://github.com/user-attachments/assets/64552eda-3238-4d41-b33b-90bd6da8d046" />



\---

### 1.6. Tổng kết và bài học kinh nghiệm (Bài tập 1)

1. **Các lỗi kỹ thuật đã gặp phải và phương pháp khắc phục:**

   * *Lỗi khởi chạy bản phân phối Ubuntu sau khi kích hoạt WSL2:* Ở lần cài đặt đầu tiên, Windows mới chỉ hoàn tất bật tính năng nền WSL2 trước khi khởi động lại nên gói Ubuntu chưa được giải nén hoàn chỉnh, khiến cửa sổ dòng lệnh tự động đóng ngay khi mở. Khắc phục bằng cách chạy trực tiếp lệnh `wsl --install -d Ubuntu` trong PowerShell với quyền Administrator để tải và hoàn tất thiết lập tài khoản người dùng Linux trước khi cài đặt Docker.
   * *Lỗi container `cuong\\\_cloudflared` tự ngắt ngay sau khi khởi tạo (`Incorrect Usage: flag needs an argument: -token`):* Nguyên nhân do biến môi trường `CF\\\_TUNNEL\\\_TOKEN` trong tệp `.env` chưa nhận đúng chuỗi mã xác thực của Tunnel. Khắc phục bằng cách trích xuất chính xác chuỗi token bắt đầu bằng `eyJh...` từ giao diện quản trị Cloudflare Tunnel (mục *Add a replica $\\rightarrow$ Docker*), ghi vào tệp `.env` và khởi động lại container bằng `docker compose up -d`.
   * *Vấn đề bảo mật thông tin nhạy cảm khi lưu trữ mã nguồn:* Tệp `.env` chứa mật khẩu quản trị MariaDB và Token Cloudflare Tunnel có nguy cơ bị lộ nếu đẩy trực tiếp lên kho lưu trữ công khai. Khắc phục bằng cách khai báo `.env` trong tệp `.gitignore` và cung cấp tệp `.env.example` thay thế.
2. **Kiến thức rút ra:**

   * Hiểu rõ cơ chế điều phối đa dịch vụ (Microservices) bằng Docker Compose và cách phân giải tên miền nội bộ giữa các container thông qua tên dịch vụ (`http://nginx:80`).
   * Nắm vững nguyên lý hoạt động của Reverse Proxy và Virtual Host trên Nginx để vận hành nhiều trang web độc lập trên cùng một cổng mạng vật lý.
   * Biết cách triển khai dịch vụ từ môi trường phát triển cục bộ (localhost) ra Internet an toàn với chứng chỉ SSL/TLS thông qua Cloudflare Tunnel.

\---

## BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ RESTFUL API

### 2.1. Thiết kế Backend RESTful API trên Node-RED

Truy cập giao diện lập trình trực quan của Node-RED tại địa chỉ `http://localhost:1880` để xây dựng dịch vụ RESTful API phục vụ tra cứu, lọc và thống kê đóng góp quỹ lớp tại Endpoint **`GET /api/quylop`**. Luồng xử lý bao gồm 03 node liên kết tuần tự:

1. **Node `http in` (`GET /api/quylop`):** Lắng nghe các yêu cầu HTTP phương thức `GET` tại đường dẫn `/api/quylop` và tiếp nhận hai tham số truy vấn tùy chọn qua đối tượng `msg.req.query`:

   * `keyword`: Chuỗi từ khóa tìm kiếm theo họ tên sinh viên (không phân biệt chữ hoa, chữ thường).
   * `min`: Mức tiền đóng góp tối thiểu (VNĐ) dùng để lọc danh sách.
2. **Node `function` (`Loc \\\& Tinh Thong Ke Quy Lop`):** Thực thi thuật toán lọc dữ liệu, phân loại mức đóng góp (`Tiên phong` $\\ge 400.000$ đ, `Tích cực` $\\ge 250.000$ đ, `Hoàn thành` $< 250.000$ đ) và tính toán tổng số thành viên, tổng số tiền quỹ cùng mức đóng trung bình:

```javascript
const rawList = \\\[
    { name: "Nguyễn Văn Cương", money: 500000 },
    { name: "Trần Minh Anh", money: 350000 },
    { name: "Lê Hoàng Nam", money: 200000 },
    { name: "Phạm Thu Hà", money: 450000 },
    { name: "Vũ Đức Huy", money: 150000 },
    { name: "Đỗ Khánh Linh", money: 300000 }
];

const q = msg.req \\\&\\\& msg.req.query ? msg.req.query : {};
const keyword = (q.keyword || "").toString().trim().toLowerCase();
const minMoney = Number(q.min) || 0;

const filtered = rawList
    .filter(sv => {
        const matchName = !keyword || sv.name.toLowerCase().includes(keyword);
        const matchMoney = sv.money >= minMoney;
        return matchName \\\&\\\& matchMoney;
    })
    .map(sv => ({
        name: sv.name,
        money: sv.money,
        hang: sv.money >= 400000 ? "Tiên phong" : (sv.money >= 250000 ? "Tích cực" : "Hoàn thành")
    }));

const tongQuy = filtered.reduce((sum, sv) => sum + sv.money, 0);
const trungBinh = filtered.length > 0 ? Math.round(tongQuy / filtered.length) : 0;

msg.statusCode = 200;
msg.headers = {
    "Content-Type": "application/json; charset=utf-8"
};
msg.payload = {
    ok: true,
    msg: `Tải thành công ${filtered.length} bản ghi từ Node-RED API`,
    thong\\\_ke: {
        so\\\_thanh\\\_vien: filtered.length,
        tong\\\_quy: tongQuy,
        trung\\\_binh: trungBinh
    },
    dssv: filtered
};

return msg;
```

3. **Node `http response` (`JSON 200 OK`):** Đóng gói đối tượng `msg.payload` thành chuỗi JSON chuẩn hóa và phản hồi về cho Client với mã trạng thái `HTTP 200 OK`.


\---

### 2.2. Định tuyến API qua Nginx Reverse Proxy

Để giao diện Website 1 chạy trên giao thức `HTTPS` (`https://web1.phongtronguyenvancuong.online`) có thể giao tiếp trực tiếp với dịch vụ Node-RED chạy ở cổng `1880` mà không vi phạm chính sách bảo mật cùng nguồn gốc (**CORS**) hoặc lỗi nội dung hỗn hợp (**Mixed Content**), khối cấu hình `location /api/` được thiết lập trong tệp `nginx/conf.d/default.conf`:

```nginx
location /api/ {
    proxy\\\_pass http://nodered:1880/api/;
    proxy\\\_set\\\_header Host $host;
    proxy\\\_set\\\_header X-Real-IP $remote\\\_addr;
    proxy\\\_set\\\_header X-Forwarded-For $proxy\\\_add\\\_x\\\_forwarded\\\_for;
    proxy\\\_set\\\_header X-Forwarded-Proto $scheme;
}
```

Nhờ cấu hình này, trình duyệt chỉ cần gửi yêu cầu tới đường dẫn tương đối `/api/quylop` trên cùng tên miền `https://web1.phongtronguyenvancuong.online`; Nginx sẽ tự động chuyển tiếp yêu cầu qua mạng nội bộ Docker tới `http://nodered:1880/api/quylop` và trả kết quả về cho trình duyệt dưới giao thức HTTPS an toàn.

\---

### 2.3. Lập trình Frontend HTML/CSS/JavaScript tích hợp Fetch API

Trang giao diện Website 1 (`sites/site1/index.html`) hiển thị đầy đủ thông tin sinh viên thực hiện, cung cấp bộ lọc tương tác theo họ tên và mức tiền tối thiểu, đồng thời sử dụng hàm `fetch()` bất đồng bộ (`async/await`) trong JavaScript để gọi API và cập nhật bảng dữ liệu động:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Web 1 - Quản lý Quỹ Lớp | Nguyễn Văn Cương</title>
  <style>
    \\\* { box-sizing: border-box; }
    body { margin: 0; font-family: system-ui, -apple-system, sans-serif; font-size: 16px; line-height: 1.5; color: #0f172a; background: #f8fafc; padding: 24px 16px; }
    .container { max-width: 920px; margin: 0 auto; }
    .card { background: #fff; border: 1px solid #cbd5e1; border-radius: 10px; padding: 20px 24px; margin-bottom: 20px; }
    h1 { font-size: 1.35rem; margin: 0 0 12px; color: #1e3a8a; }
    h2 { font-size: 1.1rem; margin: 0 0 12px; }
    .info-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 10px; background: #f1f5f9; padding: 14px; border-radius: 8px; }
    .info-item span { display: block; font-size: 0.85rem; color: #475569; }
    .controls { display: flex; flex-wrap: wrap; gap: 12px; align-items: flex-end; margin-bottom: 16px; }
    .field { display: flex; flex-direction: column; gap: 4px; flex: 1; min-width: 180px; }
    label { font-size: 0.9rem; font-weight: 600; }
    input { height: 44px; padding: 0 12px; border: 1px solid #cbd5e1; border-radius: 8px; font-size: 16px; }
    button { height: 44px; padding: 0 20px; background: #1d4ed8; color: #fff; border: none; border-radius: 8px; font-size: 16px; font-weight: 600; cursor: pointer; }
    button:hover { background: #1e40af; }
    .stats { display: flex; flex-wrap: wrap; gap: 16px; margin-bottom: 14px; font-weight: 600; color: #1d4ed8; }
    .status { margin-bottom: 12px; color: #475569; font-size: 0.95rem; }
    .status.error { color: #b91c1c; font-weight: 600; }
    table { width: 100%; border-collapse: collapse; }
    th, td { text-align: left; padding: 12px; border-bottom: 1px solid #cbd5e1; }
    th { background: #f1f5f9; }
    .badge { display: inline-block; padding: 2px 10px; border-radius: 999px; font-size: 0.85rem; font-weight: 600; background: #dbeafe; color: #1e3a8a; }
  </style>
</head>
<body>
  <main class="container">
    <section class="card">
      <h1>WEBSITE 1 — CỔNG DỊCH VỤ \\\&amp; TÍCH HỢP RESTFUL API</h1>
      <div class="info-grid">
        <div class="info-item"><span>Họ và tên sinh viên</span><strong>Nguyễn Văn Cương</strong></div>
        <div class="info-item"><span>Mã sinh viên</span><strong>K235480106006</strong></div>
        <div class="info-item"><span>Lớp</span><strong>K59KMT</strong></div>
        <div class="info-item"><span>Tên học phần</span><strong>Lập Trình Web</strong></div>
      </div>
    </section>

    <section class="card">
      <h2>Tra cứu \\\&amp; Xếp loại Đóng góp Quỹ lớp (Endpoint: <code>/api/quylop</code>)</h2>
      <div class="controls">
        <div class="field">
          <label for="keyword">Tìm theo họ tên</label>
          <input id="keyword" type="text" placeholder="Ví dụ: Cương, Minh..." />
        </div>
        <div class="field">
          <label for="minMoney">Mức đóng tối thiểu (VNĐ)</label>
          <input id="minMoney" type="number" value="0" min="0" step="50000" />
        </div>
        <button id="btnFetch" type="button">Gọi API \\\&amp; Lọc dữ liệu</button>
      </div>
      <p id="statusText" class="status">Đang sẵn sàng tải dữ liệu...</p>
      <div id="statsBar" class="stats"></div>
      <table>
        <thead>
          <tr><th>STT</th><th>Họ và tên</th><th>Số tiền đóng (VNĐ)</th><th>Xếp loại</th></tr>
        </thead>
        <tbody id="tableBody"></tbody>
      </table>
    </section>
  </main>

  <script>
    const statusText = document.getElementById("statusText");
    const statsBar = document.getElementById("statsBar");
    const tableBody = document.getElementById("tableBody");

    async function loadApiData() {
      const kw = encodeURIComponent(document.getElementById("keyword").value.trim());
      const min = encodeURIComponent(document.getElementById("minMoney").value || 0);
      const url = `/api/quylop?keyword=${kw}\\\&min=${min}`;

      statusText.className = "status";
      statusText.textContent = `Đang gửi yêu cầu GET tới ${url}...`;

      try {
        const res = await fetch(url);
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data = await res.json();

        statusText.textContent = `Trạng thái API: ok=${data.ok} | Thông báo: "${data.msg}"`;
        statsBar.innerHTML = `
          <span>Số thành viên: ${data.thong\\\_ke.so\\\_thanh\\\_vien}</span>
          <span>Tổng quỹ: ${data.thong\\\_ke.tong\\\_quy.toLocaleString("vi-VN")} đ</span>
          <span>Trung bình: ${data.thong\\\_ke.trung\\\_binh.toLocaleString("vi-VN")} đ</span>
        `;
        tableBody.innerHTML = data.dssv.map((sv, i) => `
          <tr>
            <td>${i + 1}</td>
            <td><strong>${sv.name}</strong></td>
            <td>${sv.money.toLocaleString("vi-VN")} đ</td>
            <td><span class="badge">${sv.hang}</span></td>
          </tr>
        `).join("");
      } catch (err) {
        statusText.className = "status error";
        statusText.textContent = `Lỗi khi gọi API: ${err.message}`;
      }
    }

    document.getElementById("btnFetch").addEventListener("click", loadApiData);
    window.addEventListener("DOMContentLoaded", loadApiData);
  </script>
</body>
</html>
```

\---

### 2.4. Kết quả vận hành thực tế trên Website 1

1. **Truy cập trang chủ Website 1 qua tên miền thật (`https://web1.phongtronguyenvancuong.online`):**  
Khi tải trang, trình duyệt tự động gửi yêu cầu tới `/api/quylop` và hiển thị toàn bộ danh sách 06 thành viên cùng thống kê quỹ lớp:

<img width="1274" height="767" alt="Screenshot 2026-12-03 213212" src="https://github.com/user-attachments/assets/cfcf8fa0-4c34-427e-8dd8-3c416a51e6da" />


2. **Kiểm thử chức năng tìm kiếm và lọc dữ liệu động qua API:**  
Khi nhập từ khóa tìm kiếm hoặc điều chỉnh mức tiền đóng tối thiểu và nhấn **Gọi API \& Lọc dữ liệu**, giao diện cập nhật ngay danh sách và số liệu thống kê mới từ Node-RED mà không cần tải lại toàn bộ trang web:

!\[Minh chứng chức năng gọi API và lọc dữ liệu trên Website 1](images/06-web1-filter.png)

3. **Kiểm tra gói tin HTTP và dữ liệu JSON phản hồi bằng Chrome DevTools (Network):**  
Quan sát tab Network cho thấy yêu cầu `GET /api/quylop` trả về mã trạng thái **`200 OK`**, định dạng `application/json; charset=utf-8` và không phát sinh bất kỳ lỗi CORS hay Mixed Content nào:

<img width="1274" height="599" alt="Screenshot 2026-12-03 213312" src="https://github.com/user-attachments/assets/9a057adb-7224-4788-af16-3dfd4e327749" />


\---

### 2.5. Tổng kết và bài học kinh nghiệm (Bài tập 2)

1. **Các lỗi kỹ thuật đã gặp phải và phương pháp khắc phục:**

   * *Phòng tránh lỗi bảo mật CORS và Mixed Content khi tích hợp API:* Nếu mã JavaScript ở Frontend gọi trực tiếp tới địa chỉ nội bộ `http://localhost:1880/api/quylop` từ một trang web đang chạy trên `https://web1.phongtronguyenvancuong.online`, trình duyệt sẽ chặn kết nối do vi phạm chính sách cùng nguồn gốc (Cross-Origin Resource Sharing) và hạ cấp bảo mật từ HTTPS xuống HTTP (Mixed Content). Khắc phục triệt để bằng cách định tuyến `/api/` thông qua Nginx Reverse Proxy trên cùng một tên miền.
   * *Xử lý mã hóa ký tự tiếng Việt trong tham số truy vấn URL:* Khi người dùng nhập từ khóa tiếng Việt có dấu (như `"Cương"`) để tìm kiếm, chuỗi truy vấn có thể bị sai lệch nếu nối chuỗi thủ công. Khắc phục bằng cách sử dụng hàm `encodeURIComponent()` ở phía Client và thiết lập tiêu đề phản hồi `Content-Type: application/json; charset=utf-8` ở Backend Node-RED.
2. **Kiến thức rút ra:**

   * Nắm vững quy trình xây dựng dịch vụ Backend RESTful API với Node-RED, từ khâu tiếp nhận tham số truy vấn (`http in`), xử lý nghiệp vụ và tính toán dữ liệu (`function`) đến chuẩn hóa cấu trúc phản hồi JSON (`http response`).
   * Thành thạo kỹ thuật lập trình bất đồng bộ phía Client bằng `fetch()` và `async/await` để kết nối API và cập nhật giao diện DOM linh hoạt.
   * Biết cách sử dụng công cụ lập trình viên của trình duyệt (Chrome DevTools $\\rightarrow$ Network) để phân tích Header, tham số Request, mã trạng thái HTTP và dữ liệu Response trong quá trình kiểm thử ứng dụng web.



