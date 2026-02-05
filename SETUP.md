# MyBlog - Ứng Dụng Blog Đầy Đủ với Vue.js + Node.js/Express + MySQL

## 📋 Thông Tin Tài Khoản Demo

### Đăng Nhập
- **Email**: `user@example.com`
- **Mật Khẩu**: `123456`

---

## 🚀 Hướng Dẫn Setup

### 1. **Chuẩn Bị**

Cần cài đặt:
- [Node.js](https://nodejs.org/) (phiên bản 14 trở lên)
- [MySQL](https://www.mysql.com/downloads/) hoặc [MariaDB](https://mariadb.org/download/)

### 2. **Setup Backend**

```bash
# Chuyển vào thư mục backend
cd backend

# Cài đặt dependencies
npm install

# Tạo file .env từ .env.example
copy .env.example .env
# Hoặc trên macOS/Linux:
# cp .env.example .env

# Chỉnh sửa .env nếu cần
# DB_HOST=localhost
# DB_PORT=3306
# DB_NAME=myblog
# DB_USER=root
# DB_PASSWORD=
# JWT_SECRET=your-secret-key-here
# PORT=5000

# Chạy server
npm start

# Hoặc chạy ở chế độ development (tự reload khi thay đổi file)
npm run dev
```ySQL**

**Option A: Local MySQL**
```bash
# Trên Windows - Mở MySQL Command Line Client
# Hoặc dùng MySQL Workbench

# Tạo database
CREATE DATABASE myblog;

# Tạo user (optional)
CREATE USER 'bloguser'@'localhost' IDENTIFIED BY 'password123';
GRANT ALL PRIVILEGES ON myblog.* TO 'bloguser'@'localhost';
FLUSH PRIVILEGES;
```

**Option B: XAMPP (Windows)**
1. Cài [XAMPP](https://www.apachefriends.org/)
2. Khởi động Apache + MySQL
3. Truy cập phpMyAdmin: `http://localhost/phpmyadmin`
4. Tạo database `myblog`

Cập nhật file `.env`:
```
DB_HOST=localhost
DB_USER=root          # Hoặc bloguser nếu tạo user riêng
DB_PASSWORD=          # Để trống nếu không có password
DB_NAME=myblog
``
1. Đăng ký tại [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Tạo cluster
3. Lấy connection string
4. Cập nhật `MONGODB_URI` trong file `.env`

### 4. **Chạy Frontend**

Frontend chạy trực tiếp từ các file HTML. Bạn có thể:

**Option A: Mở file HTML trực tiếp**
- Mở `login.html` trong trình duyệt

**Option B: Dùng Live Server (nên dùng)**
1. Cài VS Code Extension: "Live Server"
2. Click chuột phải vào `login.html` → "Open with Live Server"
3. Server sẽ chạy tại `http://127.0.0.1:5500`

---

## 📁 Cấu Trúc Project

```
blogasm/
├── backend/                      # Backend Node.js/Express
│   ├── config/
│   │   └── database.js          # Kết nối MongoDB
│   ├── controllers/
│   │   ├── userController.js    # Logic user (đăng ký, đăng nhập, etc)
│   │   ├── postController.js    # Logic bài viết
│   │   └── commentController.js # Logic bình luận
│   ├── models/
│   │   ├── User.js              # Model user
│   │   ├── Post.js              # Model bài viết
│   │   └── Comment.js           # Model bình luận
│   ├── middleware/
│   │   └── auth.js              # JWT authentication
│   ├── routes/
│   │   ├── userRoutes.js        # Routes user
│   │   ├── postRoutes.js        # Routes bài viết
│   │   └── commentRoutes.js     # Routes bình luận
│   ├── .env.example             # Biến môi trường mẫu
│   ├── package.json             # Dependencies
│   └── server.js                # Entry point
│
├── js/                          # Frontend JavaScript
│   ├── services/
│   │   └── api.js               # API client (gọi backend)
│   ├── vue-login.js             # Vue app: đăng nhập
│   ├── vue-blog.js              # Vue app: blog cá nhân
│   ├── vue-post-blog.js         # Vue app: đăng/chỉnh sửa bài
│   ├── vue-comments.js          # Vue app: quản lý bình luận
│   └── vue-change-password.js   # Vue app: đổi mật khẩu
│
├── css/                         # CSS styles
│   ├── blog.css
│   └── login.css
│
├── login.html                   # Trang đăng nhập
├── personal-blog.html           # Blog cá nhân
├── post-blog.html               # Đăng/chỉnh sửa bài viết
├── comments.html                # Quản lý bình luận
└── change-password.html         # Đổi mật khẩu
```

---

## 🔧 API Endpoints

### **User Endpoints**
```
POST   /api/users/register           # Đăng ký
POST   /api/users/login              # Đăng nhập
GET    /api/users/profile            # Lấy profile (auth required)
PUT    /api/users/profile            # Cập nhật profile (auth required)
PUT    /api/users/change-password    # Đổi mật khẩu (auth required)
```

### **Post Endpoints**
```
GET    /api/posts/public             # Lấy tất cả bài viết công khai
GET    /api/posts/:id                # Lấy chi tiết bài viết
POST   /api/posts                    # Tạo bài viết (auth required)
GET    /api/posts                    # Lấy bài viết của user (auth required)
PUT    /api/posts/:id                # Cập nhật bài viết (auth required)
DELETE /api/posts/:id                # Xóa bài viết (auth required)
POST   /api/posts/:id/like           # Like bài viết (auth required)
```

### **Comment Endpoints**
```
GET    /api/comments/post/:postId    # Lấy bình luận của bài viết
POST   /api/comments                 # Tạo bình luận (auth required)
GET    /api/comments                 # Lấy bình luận của user (auth required)
PUT    /api/comments/:id             # Cập nhật bình luận (auth required)
DELETE /api/comments/:id             # Xóa bình luận (auth required)
POST   /api/comments/:id/like        # Like bình luận (auth required)
```

---

## ✨ Tính Năng

### **Người Dùng**
- ✅ Đăng ký tài khoản
- ✅ Đăng nhập/Đăng xuất
- ✅ Xem profile cá nhân
- ✅ Cập nhật thông tin profile
- ✅ Đổi mật khẩu (có kiểm tra độ mạnh)

### **Blog**
- ✅ Tạo bài viết
- ✅ Chỉnh sửa bài viết
- ✅ Xóa bài viết
- ✅ Lưu nháp
- ✅ Phân loại theo danh mục
- ✅ Thêm tags
- ✅ Tải ảnh bìa
- ✅ Like bài viết
- ✅ Xem số lượt xem

### **Bình Luận**
- ✅ Bình luận trên bài viết
- ✅ Xem bình luận
- ✅ Chỉnh sửa bình luận
- ✅ Xóa bình luận
- ✅ Like bình luậnySQL"**
- Kiểm tra MySQL đang chạy (Windows: Services hoặc XAMPP)
- Kiểm tra username/password trong `.env`
- Kiểm tra port (mặc định 3306)
- Kiểm tra database `myblog` đã được tạo chưa

## 🔐 Security Features

- ✅ JWT Token Authentication
- ✅ Password Hashing (bcryptjs)
- ✅ Protected Routes (auth middleware)
- ✅ Password Strength Checker
- ✅ CORS Protection

---

## 🛠️ Troubleshooting

### **Lỗi: "Cannot connect to MongoDB"**
- Kiểm tra MongoDB đang chạy
- Kiểm tra connection string trong `.env`
- Dùng MongoDB Atlas nếu cài local không được

### **Lỗi: CORS error**
- Kiểm tra backend đang chạy tại port 5000
- Kiểm tra frontend gọi đúng URL: `http://localhost:5000/api`
- CORS đã được enable trong backend

### **Lỗi: Token không hợp lệ**
- Xóa token trong localStorage
- Đăng nhập lại
- Kiểm tra JWT_SECRET trong `.env`

### **Frontend không gọi được API**
- Kiểm tra CORS policy
- Dùng Live Server thay vì mở file trực tiếp
- KySQL (Database)
- Sequelize (OR
---

## 📚 Công Nghệ Sử Dụng

**Frontend:**
- Vue.js 3 (JavaScript framework)
- Bootstrap 5 (CSS framework)
- Font Awesome (Icons)

**Backend:**
- Node.js (Runtime)
- Express.js (Web framework)
- MongoDB (Database)
- Mongoose (ODM)
- JWT (Authentication)
- bcryptjs (Password hashing)

---

## 📝 Ghi Chú

1. **Demo Account**: Bạn có thể đăng nhập với `user@example.com` / `123456`
2. **First Run**: Lần đầu sẽ cần tạo tài khoản mới
3. **Token Storage**: JWT token lưu trong localStorage
4. **Auto Logout**: Bạn sẽ bị tự động chuyển sang login nếu mất token

---

## 🤝 Hỗ Trợ

Nếu có vấn đề gì, kiểm tra:
1. Backend có chạy không (port 5000)
2. MongoDB có chạy không
3. File `.env` đã cấu hình chưa
4. Console DevTools có lỗi gì không
5. Network tab trong DevTools để xem request

---

**Happy Blogging! 📝✨**
