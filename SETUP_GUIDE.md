# Quick Setup Guide - Authentication Project 🚀

## Step 1: Install All Dependencies

Run these commands in your project root:

```bash
# Web Framework
go get -u github.com/gin-gonic/gin

# Database ORM
go get -u gorm.io/gorm
go get -u gorm.io/driver/postgres

# JWT Authentication
go get -u github.com/golang-jwt/jwt/v5

# Password Hashing
go get -u golang.org/x/crypto/bcrypt

# Environment Variables
go get -u github.com/joho/godotenv

# Input Validation
go get -u github.com/go-playground/validator/v10
```

## Step 2: Create .env File

Create a `.env` file in your project root:

```env
# Database Configuration
DB_HOST=localhost
DB_USER=postgres
DB_PASSWORD=your_password
DB_NAME=authentication_db
DB_PORT=5432

# JWT Secret (Change this in production!)
JWT_SECRET=your-super-secret-jwt-key-minimum-32-characters-long

# Server Port
PORT=8080
```

## Step 3: Verify Installation

After running the commands, your `go.mod` file should be updated with all dependencies.

Check with:
```bash
go mod tidy
go mod verify
```

## Step 4: Next Steps

1. Read `PACKAGES_RESEARCH_BANGLA.md` for detailed package information
2. Read `GO_CONCEPTS_BANGLA.md` for Go language concepts
3. Start building your authentication system!

---

**Note:** Make sure you have PostgreSQL installed and running before connecting to the database.

