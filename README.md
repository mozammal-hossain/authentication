# Authentication & User Management Service

A secure, production-ready authentication and user management microservice built with Go, featuring JWT-based authentication, role-based access control, and comprehensive security best practices.

## 🎯 Project Overview

This project is designed as a standalone authentication service that can be integrated into SaaS platforms, fintech applications, and enterprise dashboards where secure user access is critical. It provides a robust foundation for user registration, authentication, authorization, and session management.

### Real-World Applications
- **SaaS Platforms**: Multi-tenant applications requiring secure user access
- **Fintech Apps**: Financial services with strict security requirements
- **Enterprise Dashboards**: Internal tools with role-based access control
- **Microservices Architecture**: Centralized authentication for distributed systems

## ✨ Features

### Core Functionality
- ✅ **User Registration** - Secure user signup with email validation
- ✅ **User Authentication** - Login with email/password credentials
- ✅ **JWT-Based Authentication** - Stateless token-based authentication
- ✅ **Token Refresh Mechanism** - Secure token renewal without re-authentication
- ✅ **Password Security** - Bcrypt hashing with salt rounds
- ✅ **Role-Based Access Control (RBAC)** - Fine-grained permission management
- ✅ **Request Validation** - Input validation and sanitization
- ✅ **Middleware-Based Authorization** - Route-level access control
- ✅ **API Security** - CORS, rate limiting, and security headers

### Security Features
- Password hashing using bcrypt
- JWT token expiration and refresh
- Secure HTTP-only cookies (optional)
- Request rate limiting
- Input validation and sanitization
- SQL injection prevention via ORM
- Environment-based configuration

## 🛠️ Tech Stack

### Core Technologies
- **Go 1.25+** - Programming language
- **Gin Framework** - High-performance HTTP web framework
- **GORM** - ORM for database operations
- **PostgreSQL** - Relational database
- **JWT (golang-jwt/jwt/v5)** - JSON Web Token implementation
- **Bcrypt** - Password hashing

### Supporting Libraries
- **godotenv** - Environment variable management
- **validator** - Request validation
- **pgx** - PostgreSQL driver

## 📁 Project Structure

```
authentication/
├── cmd/
│   └── server/
│       └── main.go              # Application entry point
├── config/
│   ├── database.go              # Database connection configuration
│   └── env.go                   # Environment variable loader
├── internal/
│   ├── handlers/                # HTTP request handlers
│   ├── middleware/              # Authentication & authorization middleware
│   ├── models/                  # Data models (User, Role, etc.)
│   ├── repository/              # Data access layer
│   ├── service/                 # Business logic layer
│   └── utils/                   # Utility functions (JWT, password hashing)
├── migrations/                  # Database migration files
├── pkg/                         # Public packages (if any)
├── docker-compose.yml           # Docker services configuration
├── go.mod                       # Go module dependencies
├── go.sum                       # Dependency checksums
└── README.md                    # This file
```

## 🚀 Getting Started

### Prerequisites

- **Go 1.25+** installed ([Download](https://go.dev/dl/))
- **PostgreSQL 15+** installed and running
- **Docker & Docker Compose** (optional, for containerized setup)
- **Git** for version control

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd authentication
   ```

2. **Install dependencies**
   ```bash
   go mod download
   go mod tidy
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the project root:
   ```env
   # Database Configuration
   DB_HOST=localhost
   DB_USER=postgres
   DB_PASSWORD=your_secure_password
   DB_NAME=authentication_db
   DB_PORT=5432
   DB_SSLMODE=disable
   
   # JWT Configuration
   JWT_SECRET=your-super-secret-jwt-key-minimum-32-characters-long-for-production
   JWT_EXPIRATION=24h
   JWT_REFRESH_EXPIRATION=168h
   
   # Server Configuration
   PORT=8080
   GIN_MODE=debug  # Use 'release' for production
   
   # Security
   BCRYPT_COST=12
   ```

4. **Set up database with Docker (Recommended)**
   ```bash
   docker-compose up -d
   ```

   Or manually create a PostgreSQL database:
   ```sql
   CREATE DATABASE authentication_db;
   ```

5. **Run database migrations**
   ```bash
   # Run migrations (when implemented)
   # go run cmd/migrate/main.go
   ```

6. **Start the server**
   ```bash
   go run cmd/server/main.go
   ```

   The server will start on `http://localhost:8080`

### Verify Installation

Test the server health endpoint:
```bash
curl http://localhost:8080/ping
```

Expected response:
```json
{
  "message": "pong",
  "status": "Database connected successfully!"
}
```

## 📡 API Endpoints

### Authentication Endpoints

#### Register User
```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "SecurePassword123!",
  "name": "John Doe"
}
```

#### Login
```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "SecurePassword123!"
}
```

Response:
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_in": 86400
}
```

#### Refresh Token
```http
POST /api/v1/auth/refresh
Content-Type: application/json

{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### Logout
```http
POST /api/v1/auth/logout
Authorization: Bearer <access_token>
```

### User Management Endpoints

#### Get Current User
```http
GET /api/v1/users/me
Authorization: Bearer <access_token>
```

#### Update User Profile
```http
PUT /api/v1/users/me
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "name": "Updated Name",
  "email": "newemail@example.com"
}
```

## 🔒 Security Best Practices

This project implements several security best practices:

1. **Password Security**
   - Bcrypt hashing with configurable cost factor
   - Password strength validation
   - No plaintext password storage

2. **JWT Security**
   - Short-lived access tokens
   - Longer-lived refresh tokens
   - Secure token storage recommendations
   - Token rotation on refresh

3. **API Security**
   - Input validation on all endpoints
   - SQL injection prevention via ORM
   - Rate limiting (to be implemented)
   - CORS configuration
   - Security headers middleware

4. **Environment Security**
   - Sensitive data in environment variables
   - `.env` file excluded from version control
   - Production configuration recommendations

## 🧪 Testing

Run tests:
```bash
go test ./...
```

Run tests with coverage:
```bash
go test -cover ./...
```

Run tests with verbose output:
```bash
go test -v ./...
```

## 🐳 Docker Deployment

### Build Docker Image
```bash
docker build -t authentication-service .
```

### Run with Docker Compose
```bash
docker-compose up -d
```

This will start:
- PostgreSQL database on port 5432
- Authentication service on port 8080

## 📝 Development

### Code Structure

- **Handlers**: HTTP request/response handling
- **Services**: Business logic implementation
- **Repository**: Database operations abstraction
- **Middleware**: Authentication, authorization, logging
- **Models**: Data structures and database schemas
- **Utils**: Reusable utility functions

### Adding New Features

1. Define models in `internal/models/`
2. Create repository methods in `internal/repository/`
3. Implement business logic in `internal/service/`
4. Create handlers in `internal/handlers/`
5. Add routes in `cmd/server/main.go`
6. Write tests for new functionality

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Mozammal Hossain**

## 🎓 Key Skills Demonstrated

This project showcases expertise in:

- **Secure Authentication Design** - Industry-standard authentication patterns
- **JWT Lifecycle Management** - Token generation, validation, and refresh
- **Middleware Architecture** - Clean separation of concerns
- **API Security Best Practices** - Defense-in-depth security approach
- **Go Best Practices** - Clean code, error handling, and project structure
- **Database Design** - Efficient schema design with GORM
- **RESTful API Design** - Standard HTTP methods and status codes

## 📚 Additional Resources

- [Go Documentation](https://go.dev/doc/)
- [Gin Framework Documentation](https://gin-gonic.com/docs/)
- [GORM Documentation](https://gorm.io/docs/)
- [JWT.io](https://jwt.io/) - JWT debugging and information
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

## 🔮 Future Enhancements

- [ ] OAuth2 integration (Google, GitHub, etc.)
- [ ] Two-factor authentication (2FA)
- [ ] Password reset via email
- [ ] Account verification via email
- [ ] Rate limiting middleware
- [ ] Request logging and monitoring
- [ ] API documentation with Swagger/OpenAPI
- [ ] Unit and integration tests
- [ ] CI/CD pipeline
- [ ] Kubernetes deployment configurations

---

**Note**: This is a production-ready template. Ensure you:
- Change default passwords and secrets
- Use strong JWT secrets in production
- Enable SSL/TLS for database connections
- Configure proper CORS policies
- Set up monitoring and logging
- Review and update security configurations regularly

