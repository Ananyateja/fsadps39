# Spring Boot Backend Integration Guide

## Step 1: Configure CORS in Spring Boot

Add this configuration to your Spring Boot project:

```java
@Configuration
public class CorsConfig {
    
    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurer() {
            @Override
            public void addCorsMappings(CorsRegistry registry) {
                registry.addMapping("/api/**")
                        .allowedOrigins("http://localhost:5173") // React dev server
                        .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
                        .allowedHeaders("*")
                        .allowCredentials(true);
            }
        };
    }
}
```

## Step 2: Required Spring Boot Endpoints

Your Spring Boot backend should have these REST endpoints:

### Authentication Endpoints
```java
POST /api/auth/login
POST /api/auth/signup
```

### Student Endpoints
```java
GET    /api/student/projects
POST   /api/student/projects
PUT    /api/student/projects/{id}
DELETE /api/student/projects/{id}
GET    /api/student/reviews
```

### Teacher Endpoints
```java
GET  /api/teacher/projects
POST /api/teacher/projects/{id}/review
```

### Admin Endpoints
```java
GET    /api/admin/stats
GET    /api/admin/users
GET    /api/admin/projects/pending
POST   /api/admin/users
DELETE /api/admin/users/{id}
```

## Step 3: Example Spring Boot Controller

```java
@RestController
@RequestMapping("/api/auth")
@CrossOrigin(origins = "http://localhost:5173")
public class AuthController {
    
    @PostMapping("/login")
    public ResponseEntity<?> login(@RequestBody LoginRequest request) {
        // Your authentication logic
        LoginResponse response = new LoginResponse();
        response.setToken("jwt-token-here");
        response.setUser(user);
        return ResponseEntity.ok(response);
    }
    
    @PostMapping("/signup")
    public ResponseEntity<?> signup(@RequestBody SignupRequest request) {
        // Your signup logic
        return ResponseEntity.ok(user);
    }
}
```

## Step 4: Run Both Servers

1. **Start Spring Boot Backend:**
   ```bash
   # In Eclipse, right-click project -> Run As -> Spring Boot App
   # Or use Maven/Gradle
   mvn spring-boot:run
   # Backend runs on: http://localhost:8080
   ```

2. **Start React Frontend:**
   ```bash
   npm run dev
   # Frontend runs on: http://localhost:5173
   ```

## Step 5: Update API URL (if needed)

If your Spring Boot runs on a different port, update `.env` file:
```
VITE_API_URL=http://localhost:YOUR_PORT/api
```

## Step 6: Test the Connection

1. Open browser console (F12)
2. Try logging in
3. Check Network tab for API calls
4. Verify requests are going to `http://localhost:8080/api`

## Common Issues & Solutions

### Issue: CORS Error
**Solution:** Add CORS configuration in Spring Boot (Step 1)

### Issue: 404 Not Found
**Solution:** Verify endpoint URLs match in both frontend and backend

### Issue: Connection Refused
**Solution:** Make sure Spring Boot is running on port 8080

### Issue: Token not working
**Solution:** Check JWT token generation and validation in Spring Boot

## Example Response Format

Your Spring Boot should return JSON in this format:

**Login Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "role": "student"
  }
}
```

**Projects Response:**
```json
[
  {
    "id": 1,
    "title": "E-commerce Website",
    "description": "Full stack e-commerce app",
    "score": 85,
    "status": "Reviewed"
  }
]
```

## Security Notes

- Use HTTPS in production
- Implement proper JWT token validation
- Add rate limiting
- Validate all inputs
- Use environment variables for sensitive data

## Production Deployment

Update `.env.production`:
```
VITE_API_URL=https://your-backend-domain.com/api
```

Build frontend:
```bash
npm run build
```

Deploy `dist` folder to your hosting service.
