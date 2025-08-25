Date: 13 May 2025
Tags: [[Go]], [[Programming]]
# Introduction
As applications grow in complexity, managing who can access what becomes increasingly important. Role-Based Access Control (RBAC) is a proven approach to streamline and secure access management by assigning permissions to roles rather than individual users. This not only simplifies authorization logic but also makes it more maintainable and scalable.

In this article, we’ll explore how to implement RBAC in a Go application—from defining roles and permissions to enforcing access control in your routes. By the end, you’ll have a clear understanding of how to integrate RBAC into your own Go projects using idiomatic patterns and best practices.

# Role-Based Access Control
**Role-Based Access Control (RBAC)** is an approach to restricting system access based on the roles of individual users within an organization. Instead of assigning permissions directly to each user, RBAC groups permissions into roles, and users are assigned to those roles. This makes managing permissions much more efficient and secure, especially as the number of users grows.

### Benefits of RBAC
- **Scalability**: Easier to manage permissions as the number of users grows.
- **Security**: Reduces risk by applying the principle of least privilege—users only get permissions they need.
- **Maintainability**: Updating permissions in one place (the role) updates access for all users assigned to it.
- **Auditability**: Simplifies tracking of who has access to what, which helps in compliance and security audits.

# How to implement RBAC in Go
## Create the User model
For simplicity I'll just create the user entity with username, password, and role.
```Go
type User struct {

	Username string `json:"username" gorm:"unique"`
	
	Password string `json:"password"`
	
	Role string `json:"roles" gorm:"not null"`

}
```

Create controllers for register. In this case I will create two controller for the user and the admin. In each controller will set the role for the user.
```Go

// Dependency Injection for DB
type AuthController struct {

	db *gorm.DB

}

func NewAuthController(db *gorm.DB) *AuthController {

	return &AuthController{db: db}

}

  

func (h *AuthController) RegisterUser(ctx *gin.Context) {

	var req dto.RegisterRequest
	
	if err := ctx.ShouldBindJSON(&req); err != nil {
	
		ctx.JSON(400, gin.H{"error": err.Error()})
		
		return
	
	}

	hashedPassword, err := bcrypt.GenerateFromPassword([]byte(req.Password), bcrypt.DefaultCost)
	
	if err != nil {
	
		ctx.JSON(400, gin.H{"error": err.Error()})
		
		return
	
	}
	
	user := model.User{
	
		Username: req.Username,
		
		Password: string(hashedPassword),
		
		Role: "user",
	
	}

	err = h.db.Create(&user).Error

	if err != nil {
	
		ctx.JSON(400, gin.H{"error": err.Error()})
	
		return

	}
	ctx.JSON(http.StatusOK, gin.H{"message": "user registered successfully"})
}

  

func (h *AuthController) RegisterAdmin(ctx *gin.Context) {

	var req dto.RegisterRequest

	if err := ctx.ShouldBindJSON(&req); err != nil {
	
		ctx.JSON(400, gin.H{"error": err.Error()})
	
		return
	
	}
	
	hashedPassword, err := bcrypt.GenerateFromPassword([]byte(req.Password), bcrypt.DefaultCost)
	
	if err != nil {
	
		ctx.JSON(400, gin.H{"error": err.Error()})
	
		return
	
	}
		
	user := model.User{
	
		Username: req.Username,
	
		Password: string(hashedPassword),
	
		Role: "admin",
	
	}
	
	err = h.db.Create(&user).Error
	
	if err != nil {
	
		ctx.JSON(400, gin.H{"error": err.Error()})
	
		return
	
	}
	
	ctx.JSON(http.StatusOK, gin.H{"message": "user registered successfully"})
}
```

## Setup Middleware
The middleware will filter the endpoint from user request. For example, if the user want to access Create Product endpoint, the middleware will check if the user is admin or not.
```Go
func RoleMiddleware(role string) gin.HandlerFunc {

	return func(ctx *gin.Context) {
	
	// Get token from cookie
	
		tokenString, err := ctx.Cookie("Authorization")
		
		if err != nil || tokenString == "" {
		
			ctx.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{"error": "authorization cookie missing"})
		
			return
		
		}
		
		// Validate token
		
		claims, err := utils.ValidateToken(tokenString)
		
		if err != nil {
		
			ctx.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{"error": "invalid or expired token"})
		
			return
		
		}
		
		if role == claims.Role {
		
		// Set claims in context
		
			ctx.Set("username", claims.Username)
			ctx.Set("role", claims.Role)
			ctx.Next()
		
		} else {
		
			ctx.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{"error": "wrong role"})
		
			return
		}
	}
}
```

# Conclusion
Implementing Role-Based Access Control (RBAC) is essential for building secure and maintainable applications. By assigning permissions to roles rather than individual users, RBAC allows you to enforce access policies in a clean, scalable, and consistent way.

By understanding the core concepts—users, roles, permissions, and resources—you can design an access control system that not only protects your application but also simplifies how you manage user access over time. If you want to see the full implementation of RBAC in Go you can check in this repository.

