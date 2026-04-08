# 🔴 Viettel Store — Website Thương Mại Điện Tử

Website bán hàng hiện đại cho thương hiệu Viettel: Camera TV350, Internet cáp quang & SIM điện thoại.

---

## 🚀 Chạy nhanh (File HTML đơn)

Mở file `index.html` trực tiếp trong trình duyệt — **không cần cài đặt gì**.

```bash
# Hoặc dùng live server
npx serve .
```

---

## 📁 Cấu trúc project mở rộng (Full-stack)

```
viettel-store/
│
├── frontend/                    # React / Next.js
│   ├── public/
│   │   └── images/
│   ├── src/
│   │   ├── components/
│   │   │   ├── layout/
│   │   │   │   ├── Header.jsx
│   │   │   │   ├── Footer.jsx
│   │   │   │   ├── Navbar.jsx
│   │   │   │   └── TopBar.jsx
│   │   │   ├── ui/
│   │   │   │   ├── Button.jsx
│   │   │   │   ├── Card.jsx
│   │   │   │   ├── Modal.jsx
│   │   │   │   ├── Toast.jsx
│   │   │   │   └── Badge.jsx
│   │   │   ├── home/
│   │   │   │   ├── HeroBanner.jsx
│   │   │   │   ├── ProductSlider.jsx
│   │   │   │   ├── InternetPackages.jsx
│   │   │   │   ├── Testimonials.jsx
│   │   │   │   └── PromoPopup.jsx
│   │   │   ├── camera/
│   │   │   │   ├── CameraList.jsx
│   │   │   │   ├── CameraDetail.jsx
│   │   │   │   └── ProductSpecs.jsx
│   │   │   ├── internet/
│   │   │   │   ├── PackageGrid.jsx
│   │   │   │   ├── CoverageChecker.jsx
│   │   │   │   └── RegisterForm.jsx
│   │   │   ├── sim/
│   │   │   │   ├── SimFilter.jsx
│   │   │   │   ├── SimGrid.jsx
│   │   │   │   └── DataPackages.jsx
│   │   │   ├── cart/
│   │   │   │   ├── CartItem.jsx
│   │   │   │   ├── CartSummary.jsx
│   │   │   │   └── PaymentMethods.jsx
│   │   │   └── chat/
│   │   │       ├── ChatFab.jsx
│   │   │       └── ChatWindow.jsx
│   │   ├── pages/
│   │   │   ├── index.jsx          (Trang chủ)
│   │   │   ├── camera/
│   │   │   │   ├── index.jsx
│   │   │   │   └── [id].jsx
│   │   │   ├── internet/index.jsx
│   │   │   ├── sim/index.jsx
│   │   │   ├── cart/index.jsx
│   │   │   ├── checkout/index.jsx
│   │   │   ├── auth/
│   │   │   │   ├── login.jsx
│   │   │   │   └── register.jsx
│   │   │   ├── account/
│   │   │   │   ├── orders.jsx
│   │   │   │   └── profile.jsx
│   │   │   └── admin/
│   │   │       ├── index.jsx      (Dashboard)
│   │   │       ├── orders.jsx
│   │   │       ├── products.jsx
│   │   │       ├── customers.jsx
│   │   │       └── promotions.jsx
│   │   ├── store/                 (Zustand / Redux)
│   │   │   ├── cartStore.js
│   │   │   ├── authStore.js
│   │   │   └── uiStore.js
│   │   ├── hooks/
│   │   │   ├── useCart.js
│   │   │   ├── useAuth.js
│   │   │   └── useSearch.js
│   │   ├── services/
│   │   │   ├── api.js             (Axios config)
│   │   │   ├── productService.js
│   │   │   ├── orderService.js
│   │   │   └── authService.js
│   │   └── styles/
│   │       ├── globals.css
│   │       └── variables.css
│   ├── package.json
│   └── next.config.js
│
├── backend/                     # Node.js + Express
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   ├── productController.js
│   │   │   ├── orderController.js
│   │   │   ├── simController.js
│   │   │   └── adminController.js
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   ├── Product.js
│   │   │   ├── Order.js
│   │   │   ├── Sim.js
│   │   │   ├── InternetPackage.js
│   │   │   └── Promotion.js
│   │   ├── routes/
│   │   │   ├── auth.routes.js
│   │   │   ├── product.routes.js
│   │   │   ├── order.routes.js
│   │   │   ├── sim.routes.js
│   │   │   └── admin.routes.js
│   │   ├── middleware/
│   │   │   ├── auth.middleware.js
│   │   │   ├── admin.middleware.js
│   │   │   └── upload.middleware.js
│   │   ├── services/
│   │   │   ├── emailService.js    (Nodemailer)
│   │   │   ├── smsService.js      (VNPT/Viettel SMS)
│   │   │   ├── paymentService.js  (MoMo, VNPay)
│   │   │   └── uploadService.js   (Cloudinary)
│   │   ├── utils/
│   │   │   ├── jwt.js
│   │   │   ├── bcrypt.js
│   │   │   └── pagination.js
│   │   └── config/
│   │       ├── database.js
│   │       └── env.js
│   ├── app.js
│   ├── server.js
│   └── package.json
│
├── database/
│   ├── migrations/
│   │   ├── 001_users.sql
│   │   ├── 002_products.sql
│   │   ├── 003_orders.sql
│   │   └── 004_sim.sql
│   └── seeds/
│       ├── products.seed.js
│       ├── sim.seed.js
│       └── users.seed.js
│
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## 🛠️ Cài đặt & Chạy Full-stack

### Backend (Node.js + Express + MySQL)

```bash
cd backend
npm install

# Tạo file .env
cp .env.example .env

# Chạy migrations
npm run migrate

# Seed dữ liệu mẫu
npm run seed

# Khởi động server
npm run dev     # Development (nodemon)
npm start       # Production
```

### Frontend (Next.js)

```bash
cd frontend
npm install
npm run dev     # http://localhost:3000
```

### Docker Compose (khuyến nghị)

```bash
docker-compose up -d
```

---

## ⚙️ Biến môi trường (.env)

```env
# Database
DB_HOST=localhost
DB_PORT=3306
DB_NAME=viettel_store
DB_USER=root
DB_PASS=password

# JWT
JWT_SECRET=your-secret-key-here
JWT_EXPIRES=7d

# MoMo Payment
MOMO_PARTNER_CODE=xxx
MOMO_ACCESS_KEY=xxx
MOMO_SECRET_KEY=xxx

# VNPay
VNPAY_TMN_CODE=xxx
VNPAY_HASH_SECRET=xxx

# Cloudinary (upload ảnh)
CLOUDINARY_NAME=xxx
CLOUDINARY_API_KEY=xxx
CLOUDINARY_API_SECRET=xxx

# Email (SMTP)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your@gmail.com
SMTP_PASS=app-password

# Server
PORT=5000
NODE_ENV=development
```

---

## 📊 Dữ liệu mẫu có sẵn

### Sản phẩm
| Tên | Danh mục | Giá |
|-----|----------|-----|
| Camera TV350 4K Dome | Camera | 2.890.000₫ |
| Camera TV350 PTZ Pro | Camera | 4.290.000₫ |
| Internet SuperNet 200Mbps | Internet | 199.000₫/tháng |
| Internet Ultra 500Mbps | Internet | 349.000₫/tháng |
| SIM số 0963.888.999 | SIM | 1.500.000₫ |
| SIM số 0977.999.999 | SIM | 12.000.000₫ |

### Tài khoản mẫu
- **Admin:** admin@viettel.com / Admin@123
- **User:** user@test.com / User@123

### Mã giảm giá mẫu
- `VIETTEL30` — Giảm 30% tất cả sản phẩm
- `CAMERA20` — Giảm 20% camera

---

## ✨ Tính năng đã triển khai (file index.html)

### Frontend
- [x] Trang chủ với Hero Banner, slider sản phẩm, gói internet
- [x] Trang Camera TV350 với chi tiết sản phẩm, thông số kỹ thuật, đánh giá
- [x] Trang Internet với kiểm tra vùng phủ sóng, form đăng ký
- [x] Trang SIM với bộ lọc số đẹp, gói data
- [x] Giỏ hàng với thêm/xóa, thay đổi số lượng, áp mã giảm giá
- [x] Thanh toán với MoMo, VNPay, chuyển khoản
- [x] Đăng ký / Đăng nhập với Google, Facebook
- [x] Admin Dashboard với thống kê, biểu đồ doanh thu
- [x] Quản lý đơn hàng, sản phẩm, khách hàng, khuyến mãi
- [x] Chatbot AI tư vấn tự động
- [x] Popup khuyến mãi
- [x] Dark mode
- [x] Responsive mobile / tablet / desktop
- [x] Toast notifications
- [x] Tìm kiếm nhanh

### Cần thêm khi triển khai thực tế
- [ ] Kết nối database
- [ ] API backend thực tế
- [ ] Tích hợp thanh toán MoMo/VNPay
- [ ] Google Maps cửa hàng
- [ ] Push notification (Firebase FCM)
- [ ] Live chat Socket.IO
- [ ] SEO meta tags đầy đủ
- [ ] Analytics (GA4)
- [ ] Image optimization
- [ ] CDN

---

## 🎨 Công nghệ sử dụng

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, Vanilla JS (hoặc React/Next.js) |
| Backend | Node.js + Express.js |
| Database | MySQL (hoặc MongoDB) |
| Auth | JWT + bcrypt |
| Payment | MoMo API, VNPay |
| Upload | Cloudinary |
| Realtime | Socket.IO |
| Deployment | Docker + Nginx |

---

*Viettel Store v1.0 · 2025*
