# Apical Mapping Project Backend

Backend API cho dự án Apical Mapping được xây dựng với Node.js, TypeScript, và PostgreSQL.

## Tính năng

- ✅ **TypeScript** - Type safety và development experience tốt hơn
- ✅ **Express.js** - Web framework nhanh và linh hoạt
- ✅ **PostgreSQL** - Cơ sở dữ liệu quan hệ mạnh mẽ
- ✅ **Knex.js** - Query builder và migration tool
- ✅ **ESLint & Prettier** - Code formatting và linting
- ✅ **Path Aliases** - Import paths sạch hơn với @/ prefix
- ✅ **JWT Authentication** - Bảo mật API với JSON Web Tokens
- ✅ **Role-based Authorization** - Phân quyền người dùng
- ✅ **Request Validation** - Validate dữ liệu với Joi
- ✅ **Rate Limiting** - Bảo vệ API khỏi spam
- ✅ **Logging** - Ghi log với Winston
- ✅ **Security Headers** - Bảo mật với Helmet
- ✅ **CORS** - Cross-Origin Resource Sharing
- ✅ **Error Handling** - Xử lý lỗi tập trung
- ✅ **Testing Setup** - Jest configuration
- ✅ **API Documentation** - Cấu trúc RESTful API

## Cấu trúc dự án

```
src/
├── config/           # Cấu hình ứng dụng
├── controllers/      # Controllers xử lý request/response
├── database/         # Database connection và migrations
│   ├── migrations/   # Database migrations
│   └── seeds/        # Database seeds
├── middleware/       # Custom middleware
├── models/           # Database models
├── routes/           # API routes
├── services/         # Business logic
├── types/            # TypeScript type definitions
├── utils/            # Utility functions
├── validators/       # Request validation schemas
├── app.ts           # Express app configuration
└── server.ts        # Server entry point
```

## Cài đặt

1. **Clone repository và cài đặt dependencies:**
```bash
npm install
```

2. **Thiết lập environment variables:**
```bash
cp .env.example .env
```

Cập nhật các giá trị trong `.env`:
```env
NODE_ENV=development
PORT=3000

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=apical_mapping
DB_USER=postgres
DB_PASSWORD=your_password

# JWT
JWT_SECRET=your-super-secret-jwt-key-here
JWT_EXPIRES_IN=7d
```

3. **Tạo database:**
```sql
CREATE DATABASE apical_mapping;
```

4. **Chạy migrations:**
```bash
npm run migrate
```

5. **Seed dữ liệu mẫu (optional):**
```bash
npm run seed
```

## Development

### Scripts có sẵn

```bash
# Development
npm run dev          # Chạy server với hot reload
npm run build        # Build TypeScript sang JavaScript
npm start           # Chạy production server

# Code Quality
npm run lint        # Chạy ESLint
npm run lint:fix    # Fix các lỗi ESLint tự động
npm run format      # Format code với Prettier
npm run format:check # Check format code

# Database
npm run migrate     # Chạy migrations
npm run migrate:rollback # Rollback migration
npm run seed        # Chạy seeds

# Testing
npm test           # Chạy tests
npm run test:watch # Chạy tests với watch mode
npm run test:coverage # Chạy tests với coverage
```

### Development workflow

1. Tạo feature branch từ main
2. Implement feature với TypeScript
3. Chạy linting và formatting: `npm run lint:fix && npm run format`
4. Test API endpoints
5. Commit và push changes

## API Endpoints

### Authentication
- `POST /api/auth/register` - Đăng ký user mới
- `POST /api/auth/login` - Đăng nhập
- `GET /api/auth/profile` - Lấy thông tin profile (requires auth)

### Users (Protected)
- `GET /api/users` - Lấy danh sách users (admin only)
- `GET /api/users/:id` - Lấy thông tin user theo ID
- `PUT /api/users/:id` - Cập nhật thông tin user
- `DELETE /api/users/:id` - Xóa user (admin only)

### Health Check
- `GET /api/health` - Kiểm tra trạng thái API

## Database Schema

### Users Table
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR UNIQUE NOT NULL,
  password VARCHAR NOT NULL,
  first_name VARCHAR NOT NULL,
  last_name VARCHAR NOT NULL,
  role VARCHAR CHECK (role IN ('admin', 'user')) DEFAULT 'user',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

## Authentication

API sử dụng JWT (JSON Web Tokens) cho authentication. Để truy cập các protected endpoints:

1. Đăng nhập qua `/api/auth/login` để nhận token
2. Include token trong header: `Authorization: Bearer <token>`

## Error Handling

API trả về consistent error format:

```json
{
  "success": false,
  "message": "Error message",
  "error": "Detailed error info",
  "errors": [] // Validation errors (if any)
}
```

## Security Features

- **Helmet**: Security headers
- **CORS**: Cross-origin resource sharing
- **Rate Limiting**: Protect against DDoS
- **Input Validation**: Joi schema validation
- **Password Hashing**: bcryptjs
- **JWT Authentication**: Secure token-based auth

## Path Aliases

Dự án sử dụng path aliases để import sạch hơn:

```typescript
// Thay vì
import { config } from '../../../config';

// Sử dụng
import { config } from '@/config';
```

Các aliases có sẵn:
- `@/*` - src/*
- `@/config/*` - src/config/*
- `@/controllers/*` - src/controllers/*
- `@/services/*` - src/services/*
- `@/models/*` - src/models/*
- `@/middleware/*` - src/middleware/*
- `@/routes/*` - src/routes/*
- `@/utils/*` - src/utils/*
- `@/types/*` - src/types/*
- `@/database/*` - src/database/*
- `@/validators/*` - src/validators/*

## Production Deployment

1. Build project: `npm run build`
2. Set environment variables
3. Run migrations: `npm run migrate`
4. Start server: `npm start`

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests and linting
5. Submit a pull request

## License

ISC
