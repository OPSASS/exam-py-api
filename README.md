# Exam Python API

REST API được xây dựng với FastAPI, PostgreSQL, và JWT Authentication.

## 🚀 Tính năng

- ✅ CRUD Operations cho User
- ✅ JWT Authentication & Authorization
- ✅ Password Hashing với bcrypt
- ✅ PostgreSQL Database với SQLAlchemy ORM
- ✅ Data Validation với Pydantic
- ✅ Auto-generated API Documentation (Swagger/OpenAPI)
- ✅ Docker & Docker Compose
- ✅ Role-based Access Control
- ✅ Health Check Endpoint

## 📋 Yêu cầu

- Python 3.11+
- Docker & Docker Compose (optional)
- PostgreSQL 15+ (nếu không dùng Docker)

## 🛠️ Cài đặt

### Cách 1: Chạy với Docker (Khuyên dùng)

```bash
# Clone repository
git clone https://github.com/OPSASS/exam-py-api.git
cd exam-py-api

# Build và start containers
docker-compose up -d --build

# Xem logs
docker-compose logs -f
```

API sẽ chạy tại: http://localhost:8000

### Cách 2: Chạy local

```bash
# Clone repository
git clone https://github.com/OPSASS/exam-py-api.git
cd exam-py-api

# Tạo virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate  # Windows

# Cài đặt dependencies
pip install -r requirements.txt

# Tạo file .env
cp .env.example .env
# Chỉnh sửa .env với thông tin database của bạn

# Chạy server
uvicorn app.main:app --reload
```

## 📚 API Documentation

Sau khi chạy server, truy cập:

- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

## 🔑 API Endpoints

### Authentication

| Method | Endpoint         | Description               |
| ------ | ---------------- | ------------------------- |
| POST   | `/auth/register` | Đăng ký user mới          |
| POST   | `/auth/login`    | Login và lấy access token |

### Users

| Method | Endpoint            | Description                 | Auth Required |
| ------ | ------------------- | --------------------------- | ------------- |
| GET    | `/users/`           | Lấy danh sách users         | ✅            |
| GET    | `/users/me/profile` | Lấy thông tin user hiện tại | ✅            |
| GET    | `/users/{id}`       | Lấy user theo ID            | ✅            |
| PUT    | `/users/{id}`       | Update user                 | ✅            |
| DELETE | `/users/{id}`       | Delete user                 | ✅            |

### System

| Method | Endpoint  | Description   |
| ------ | --------- | ------------- |
| GET    | `/`       | Root endpoint |
| GET    | `/health` | Health check  |

## 💡 Ví dụ sử dụng

### 1. Đăng ký user

```bash
curl -X POST "http://localhost:8000/auth/register" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "username": "testuser",
    "password": "password123",
    "full_name": "Test User"
  }'
```

### 2. Login

```bash
curl -X POST "http://localhost:8000/auth/login" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=testuser&password=password123"
```

Response:

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

### 3. Lấy thông tin user (cần token)

```bash
curl -X GET "http://localhost:8000/users/me/profile" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

## 🐳 Docker Commands

```bash
# Build image
docker-compose build

# Start containers
docker-compose up -d

# Stop containers
docker-compose down

# Xem logs
docker-compose logs -f

# Vào shell container
docker-compose exec api bash

# Rebuild
docker-compose down
docker-compose build --no-cache
docker-compose up -d
```

Hoặc dùng Makefile:

```bash
make build    # Build image
make up       # Start containers
make down     # Stop containers
make logs     # Xem logs
make shell    # Vào shell
make clean    # Clean up
```

## 📁 Cấu trúc thư mục

```
Directory structure:
└── exam-py-api/
    ├── app/
    │   ├── config.py
    │   ├── database.py
    │   ├── main.py
    │   ├── models/
    │   │   ├── user.py
    │   │   └── __init__.py
    │   ├── routers/
    │   │   ├── auth.py
    │   │   ├── users.py
    │   │   └── __init__.py
    │   ├── schemas/
    │   │   ├── user.py
    │   │   └── __init__.py
    │   ├── services/
    │   │   ├── auth.py
    │   │   └── __init__.py
    │   ├── __init__.py
    ├── Dockerfile
    ├── docker_compose.yml
    ├── nginx.conf
    ├── README.md
    └── requirements.txt
```

## 🔒 Security

- Passwords được hash với bcrypt
- JWT tokens cho authentication
- Đổi `SECRET_KEY` trong production
- Sử dụng HTTPS trong production
- Set `DEBUG=False` trong production

## 🧪 Testing

```bash
# Chạy tests
pytest

# Với coverage
pytest --cov=app tests/
```

## 📦 Production Deployment

```bash
# Build production image
docker-compose -f docker-compose.prod.yml build

# Start production
docker-compose -f docker-compose.prod.yml up -d

# Hoặc dùng Makefile
make prod-build
make prod
```

## 🤝 Contributing

1. Fork repository
2. Tạo feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Mở Pull Request

## 📝 License

MIT License
