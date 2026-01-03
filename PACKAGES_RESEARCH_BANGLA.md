# Go Authentication Project - Package Research Guide 📚

## একবার ছিলো একজন Developer...

রহিম আবার এসেছে! এবার সে তার authentication project এর জন্য প্রয়োজনীয় packages নিয়ে গবেষণা করছে। চলো তার সাথে একসাথে শিখি! 🚀

---

## ১. Gin-Gonic/Gin: ওয়েব ফ্রেমওয়ার্কের রাজা 👑

### Package: `github.com/gin-gonic/gin`

**গল্পটা হলো:**
Flutter এ তুমি `http` package ব্যবহার করে API call করো, কিন্তু Go তে তুমি একটা **complete web server** বানাবে! Gin হলো সেই server এর জন্য সবচেয়ে popular framework।

### কেন Gin?

**Flutter এর সাথে তুলনা:**
```dart
// Flutter - Client side
final response = await http.get(Uri.parse('https://api.example.com/users'));
```

```go
// Go - Server side (Gin)
r := gin.Default()
r.GET("/users", func(c *gin.Context) {
    c.JSON(200, gin.H{"users": []})
})
r.Run(":8080") // Server চালু!
```

### Key Features:

1. **Routing (রাউটিং)**
   ```go
   r.GET("/users", getUsers)      // GET request
   r.POST("/users", createUser)   // POST request
   r.PUT("/users/:id", updateUser) // PUT with parameter
   r.DELETE("/users/:id", deleteUser)
   ```

2. **Middleware (মিডলওয়্যার)**
   ```go
   // Authentication middleware
   r.Use(authMiddleware)
   
   // CORS middleware
   r.Use(corsMiddleware)
   ```

3. **JSON Binding**
   ```go
   type User struct {
       Name  string `json:"name"`
       Email string `json:"email"`
   }
   
   func createUser(c *gin.Context) {
       var user User
       c.ShouldBindJSON(&user) // Automatically parse JSON
   }
   ```

4. **Performance**
   - খুবই fast (high performance)
   - Minimal memory footprint
   - Perfect for REST APIs

### Installation:
```bash
go get -u github.com/gin-gonic/gin
```

### Real-world Example:
```go
package main

import "github.com/gin-gonic/gin"

func main() {
    r := gin.Default()
    
    r.GET("/ping", func(c *gin.Context) {
        c.JSON(200, gin.H{
            "message": "pong",
        })
    })
    
    r.Run() // Default port 8080
}
```

**মূল কথা:** Gin = Express.js (Node.js) বা FastAPI (Python) এর মতো, কিন্তু Go তে! 🎯

---

## ২. GORM: ডাটাবেসের সহায়ক 🤝

### Packages: 
- `gorm.io/gorm` (Core ORM)
- `gorm.io/driver/postgres` (PostgreSQL Driver)

**গল্পটা হলো:**
Flutter এ তুমি `sqflite` বা `hive` ব্যবহার করো local database এর জন্য। Go তে GORM হলো **SQL database** এর জন্য সবচেয়ে powerful ORM!

### কেন GORM?

**Flutter vs Go:**
```dart
// Flutter - Local database
await db.insert('users', {'name': 'John', 'email': 'john@example.com'});
```

```go
// Go - GORM (PostgreSQL/MySQL/etc)
user := User{Name: "John", Email: "john@example.com"}
db.Create(&user) // Automatic SQL generation!
```

### Key Features:

1. **Model Definition (মডেল ডেফিনিশন)**
   ```go
   type User struct {
       ID        uint      `gorm:"primaryKey"`
       Name      string    `gorm:"not null"`
       Email     string    `gorm:"uniqueIndex"`
       CreatedAt time.Time
       UpdatedAt time.Time
   }
   ```

2. **Database Operations (CRUD)**
   ```go
   // Create
   db.Create(&user)
   
   // Read
   db.First(&user, 1)              // Find by ID
   db.Where("email = ?", email).First(&user)
   
   // Update
   db.Model(&user).Update("name", "New Name")
   
   // Delete
   db.Delete(&user)
   ```

3. **Migrations (মাইগ্রেশন)**
   ```go
   db.AutoMigrate(&User{}, &Post{}) // Automatic table creation
   ```

4. **Relationships (সম্পর্ক)**
   ```go
   type User struct {
       ID    uint
       Posts []Post `gorm:"foreignKey:UserID"`
   }
   
   type Post struct {
       ID     uint
       UserID uint
       User   User
   }
   ```

### Installation:
```bash
go get -u gorm.io/gorm
go get -u gorm.io/driver/postgres
```

### Database Connection:
```go
import (
    "gorm.io/driver/postgres"
    "gorm.io/gorm"
)

dsn := "host=localhost user=postgres password=secret dbname=mydb port=5432 sslmode=disable"
db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})
```

**মূল কথা:** GORM = Django ORM বা Laravel Eloquent এর মতো, কিন্তু Go তে! 🎯

---

## ৩. JWT: নিরাপত্তার চাবি 🔐

### Package: `github.com/golang-jwt/jwt/v5`

**গল্পটা হলো:**
Flutter এ তুমি `shared_preferences` বা `secure_storage` এ token save করো। Go তে তুমি সেই **JWT token create এবং verify** করবে!

### JWT কি?

**JWT = JSON Web Token**
- Stateless authentication
- Token-based security
- No need to store sessions in database

### Key Features:

1. **Token Creation (টোকেন তৈরি)**
   ```go
   import "github.com/golang-jwt/jwt/v5"
   
   claims := jwt.MapClaims{
       "user_id": 123,
       "email": "user@example.com",
       "exp": time.Now().Add(time.Hour * 24).Unix(),
   }
   
   token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
   tokenString, err := token.SignedString([]byte("your-secret-key"))
   ```

2. **Token Verification (টোকেন যাচাই)**
   ```go
   token, err := jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
       return []byte("your-secret-key"), nil
   })
   
   if claims, ok := token.Claims.(jwt.MapClaims); ok && token.Valid {
       userID := claims["user_id"]
   }
   ```

3. **Custom Claims (কাস্টম ক্লেইম)**
   ```go
   type CustomClaims struct {
       UserID uint   `json:"user_id"`
       Email  string `json:"email"`
       jwt.RegisteredClaims
   }
   ```

### Installation:
```bash
go get -u github.com/golang-jwt/jwt/v5
```

### Real-world Example:
```go
// Generate JWT after login
func GenerateToken(userID uint, email string) (string, error) {
    claims := jwt.MapClaims{
        "user_id": userID,
        "email":   email,
        "exp":     time.Now().Add(24 * time.Hour).Unix(),
    }
    
    token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
    return token.SignedString([]byte(os.Getenv("JWT_SECRET")))
}

// Verify JWT in middleware
func AuthMiddleware(c *gin.Context) {
    tokenString := c.GetHeader("Authorization")
    // Verify and extract user info
}
```

**মূল কথা:** JWT = Session token, কিন্তু stateless! Client এ store করে, server verify করে! 🎯

---

## ৪. Bcrypt: পাসওয়ার্ডের রক্ষক 🛡️

### Package: `golang.org/x/crypto/bcrypt`

**গল্পটা হলো:**
Flutter এ তুমি password field এ `obscureText: true` করো UI তে। Go তে তুমি password **hash** করবে database এ save করার আগে!

### কেন Bcrypt?

**Security Best Practice:**
- Never store plain text passwords
- Use one-way hashing
- Bcrypt = Industry standard

### Key Features:

1. **Password Hashing (পাসওয়ার্ড হ্যাশ)**
   ```go
   import "golang.org/x/crypto/bcrypt"
   
   password := "mySecretPassword"
   hashedPassword, err := bcrypt.GenerateFromPassword(
       []byte(password), 
       bcrypt.DefaultCost, // Cost factor (10-12 recommended)
   )
   ```

2. **Password Verification (পাসওয়ার্ড যাচাই)**
   ```go
   storedHash := "$2a$10$..." // From database
   password := "mySecretPassword"
   
   err := bcrypt.CompareHashAndPassword(
       []byte(storedHash), 
       []byte(password),
   )
   
   if err == nil {
       // Password matches!
   }
   ```

3. **Cost Factor (কস্ট ফ্যাক্টর)**
   - Higher cost = More secure, but slower
   - Default: 10
   - Recommended: 10-12

### Installation:
```bash
go get -u golang.org/x/crypto/bcrypt
```

### Real-world Example:
```go
// Register - Hash password
func Register(c *gin.Context) {
    var user User
    c.ShouldBindJSON(&user)
    
    hashedPassword, err := bcrypt.GenerateFromPassword(
        []byte(user.Password),
        bcrypt.DefaultCost,
    )
    user.Password = string(hashedPassword)
    
    db.Create(&user)
}

// Login - Verify password
func Login(c *gin.Context) {
    var input User
    c.ShouldBindJSON(&input)
    
    var user User
    db.Where("email = ?", input.Email).First(&user)
    
    err := bcrypt.CompareHashAndPassword(
        []byte(user.Password),
        []byte(input.Password),
    )
    
    if err == nil {
        // Generate JWT token
    }
}
```

**মূল কথা:** Bcrypt = One-way encryption! Hash করে save করো, compare করে verify করো! 🎯

---

## ৫. Godotenv: কনফিগারেশনের সহায়ক ⚙️

### Package: `github.com/joho/godotenv`

**গল্পটা হলো:**
Flutter এ তুমি `.env` file use করো `flutter_dotenv` দিয়ে। Go তেও একই কাজ, কিন্তু `godotenv` দিয়ে!

### কেন Godotenv?

**Environment Variables:**
- Database credentials
- API keys
- JWT secrets
- Port numbers
- All sensitive data!

### Key Features:

1. **Load .env File (.env ফাইল লোড)**
   ```go
   import "github.com/joho/godotenv"
   
   err := godotenv.Load()
   if err != nil {
       log.Fatal("Error loading .env file")
   }
   ```

2. **Access Environment Variables (এনভায়রনমেন্ট ভেরিয়েবল অ্যাক্সেস)**
   ```go
   import "os"
   
   dbHost := os.Getenv("DB_HOST")
   dbUser := os.Getenv("DB_USER")
   jwtSecret := os.Getenv("JWT_SECRET")
   ```

3. **.env File Format (.env ফাইল ফরম্যাট)**
   ```env
   DB_HOST=localhost
   DB_USER=postgres
   DB_PASSWORD=secret123
   DB_NAME=myapp
   DB_PORT=5432
   
   JWT_SECRET=your-super-secret-key-here
   PORT=8080
   ```

### Installation:
```bash
go get -u github.com/joho/godotenv
```

### Real-world Example:
```go
package config

import (
    "log"
    "os"
    "github.com/joho/godotenv"
)

func LoadEnv() {
    err := godotenv.Load()
    if err != nil {
        log.Fatal("Error loading .env file")
    }
}

func GetEnv(key string) string {
    return os.Getenv(key)
}

// Usage:
// config.LoadEnv()
// dbHost := config.GetEnv("DB_HOST")
```

**মূল কথা:** Godotenv = Flutter এর `flutter_dotenv` এর মতো! Environment variables manage করো! 🎯

---

## ৬. Validator: ডাটা যাচাইকারী ✅

### Package: `github.com/go-playground/validator/v10`

**গল্পটা হলো:**
Flutter এ তুমি `TextFormField` এ `validator` function দিয়ে validate করো। Go তে `validator` package দিয়ে struct fields validate করো!

### কেন Validator?

**Input Validation:**
- Email format check
- Required fields
- Min/Max length
- Custom validation rules

### Key Features:

1. **Struct Tags (স্ট্রাক্ট ট্যাগ)**
   ```go
   type User struct {
       Email    string `validate:"required,email"`
       Password string `validate:"required,min=8"`
       Age      int    `validate:"gte=18,lte=100"`
       Username string `validate:"required,alphanum,min=3,max=20"`
   }
   ```

2. **Validation (ভ্যালিডেশন)**
   ```go
   import "github.com/go-playground/validator/v10"
   
   validate := validator.New()
   
   user := User{
       Email:    "invalid-email",
       Password: "123",
   }
   
   err := validate.Struct(user)
   if err != nil {
       // Handle validation errors
   }
   ```

3. **Common Validation Tags (সাধারণ ভ্যালিডেশন ট্যাগ)**
   - `required` - Field must not be empty
   - `email` - Must be valid email
   - `min=8` - Minimum length 8
   - `max=100` - Maximum length 100
   - `gte=18` - Greater than or equal to 18
   - `lte=100` - Less than or equal to 100
   - `alphanum` - Only alphanumeric characters
   - `url` - Must be valid URL

### Installation:
```bash
go get -u github.com/go-playground/validator/v10
```

### Real-world Example:
```go
type RegisterRequest struct {
    Email    string `json:"email" validate:"required,email"`
    Password string `json:"password" validate:"required,min=8"`
    Name     string `json:"name" validate:"required,min=2,max=50"`
}

func Register(c *gin.Context) {
    var req RegisterRequest
    
    // Bind JSON
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(400, gin.H{"error": err.Error()})
        return
    }
    
    // Validate
    validate := validator.New()
    if err := validate.Struct(req); err != nil {
        c.JSON(400, gin.H{"error": err.Error()})
        return
    }
    
    // Continue with registration...
}
```

**মূল কথা:** Validator = Flutter এর `TextFormField` validator এর মতো! Struct fields validate করো! 🎯

---

## Complete Integration Example (সম্পূর্ণ উদাহরণ) 🎯

### Project Structure:
```
authentication/
├── main.go
├── .env
├── go.mod
├── config/
│   └── database.go
├── models/
│   └── user.go
├── handlers/
│   └── auth.go
├── middleware/
│   └── auth.go
└── routes/
    └── routes.go
```

### main.go:
```go
package main

import (
    "log"
    "github.com/gin-gonic/gin"
    "github.com/joho/godotenv"
    "your-project/config"
    "your-project/routes"
)

func main() {
    // Load environment variables
    if err := godotenv.Load(); err != nil {
        log.Fatal("Error loading .env file")
    }
    
    // Connect to database
    config.ConnectDB()
    
    // Setup Gin router
    r := gin.Default()
    
    // Setup routes
    routes.SetupRoutes(r)
    
    // Run server
    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }
    r.Run(":" + port)
}
```

### .env:
```env
DB_HOST=localhost
DB_USER=postgres
DB_PASSWORD=your_password
DB_NAME=authentication_db
DB_PORT=5432

JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
PORT=8080
```

---

## Installation Commands (ইনস্টলেশন কমান্ড) 📦

```bash
# Initialize Go module (if not done)
go mod init github.com/your-username/authentication

# Install all packages
go get -u github.com/gin-gonic/gin
go get -u gorm.io/gorm
go get -u gorm.io/driver/postgres
go get -u github.com/golang-jwt/jwt/v5
go get -u golang.org/x/crypto/bcrypt
go get -u github.com/joho/godotenv
go get -u github.com/go-playground/validator/v10
```

---

## Package Comparison Table (প্যাকেজ তুলনা) 📊

| Package | Purpose | Flutter Equivalent | Key Feature |
|---------|---------|-------------------|-------------|
| **Gin** | Web Framework | HTTP package (client) | Server-side routing & middleware |
| **GORM** | ORM | sqflite/hive | Database operations |
| **JWT** | Authentication | shared_preferences | Token generation & verification |
| **Bcrypt** | Password Hashing | (Not in Flutter) | Secure password storage |
| **Godotenv** | Environment Config | flutter_dotenv | .env file loading |
| **Validator** | Input Validation | TextFormField validator | Struct field validation |

---

## Best Practices (সেরা অনুশীলন) ⭐

1. **Gin:**
   - Use middleware for common tasks (auth, logging, CORS)
   - Group related routes
   - Use `gin.Default()` for dev, `gin.New()` for production

2. **GORM:**
   - Always use `AutoMigrate()` for schema management
   - Use transactions for multiple operations
   - Enable query logging in development

3. **JWT:**
   - Store secret in environment variable
   - Set appropriate expiration time
   - Always verify token in middleware

4. **Bcrypt:**
   - Use `bcrypt.DefaultCost` or higher
   - Never store plain text passwords
   - Always compare hashes, never decrypt

5. **Godotenv:**
   - Never commit `.env` file to git
   - Use `.env.example` as template
   - Load once at application startup

6. **Validator:**
   - Validate early (in handlers)
   - Use descriptive error messages
   - Create custom validators for complex rules

---

## Common Pitfalls (সাধারণ ভুল) ⚠️

1. **Gin:** Forgetting to call `c.JSON()` or `c.String()` in handlers
2. **GORM:** Not handling errors from database operations
3. **JWT:** Using weak secret keys
4. **Bcrypt:** Comparing wrong way (plain text vs hash)
5. **Godotenv:** Not loading `.env` file before using `os.Getenv()`
6. **Validator:** Not validating user input before database operations

---

## Resources (সম্পদ) 📚

- **Gin:** https://gin-gonic.com/docs/
- **GORM:** https://gorm.io/docs/
- **JWT:** https://pkg.go.dev/github.com/golang-jwt/jwt/v5
- **Bcrypt:** https://pkg.go.dev/golang.org/x/crypto/bcrypt
- **Godotenv:** https://github.com/joho/godotenv
- **Validator:** https://github.com/go-playground/validator

---

## শেষ কথা 💭

এই packages গুলো দিয়ে তুমি একটা **complete authentication system** বানাতে পারবে:
- ✅ User registration with validation
- ✅ Secure password hashing
- ✅ JWT token generation
- ✅ Protected routes with middleware
- ✅ Database operations with GORM

**Remember:** 
- Security first! 🔐
- Always validate input! ✅
- Never store plain passwords! 🛡️
- Use environment variables for secrets! ⚙️

**Happy Coding!** 🚀

---

*এই guide টা তোমার authentication project এর জন্য perfect! এখন তুমি confidently এই packages গুলো use করতে পারবে!* 🎉

