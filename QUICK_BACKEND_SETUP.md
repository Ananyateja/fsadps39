# Quick Backend Integration Steps

## 1. Add CORS in Spring Boot

Create this file in your Spring Boot project:

**File: `CorsConfig.java`**

```java
package com.example.studentportfolio.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class CorsConfig implements WebMvcConfigurer {
    
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("http://localhost:5173")
                .allowedMethods("GET", "POST", "PUT", "DELETE")
                .allowedHeaders("*");
    }
}
```

## 2. Create Login Endpoint

**File: `AuthController.java`**

```java
package com.example.studentportfolio.controller;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/auth")
public class AuthController {
    
    @PostMapping("/login")
    public LoginResponse login(@RequestBody LoginRequest request) {
        // Your authentication logic here
        LoginResponse response = new LoginResponse();
        response.setEmail(request.getEmail());
        response.setRole(request.getRole());
        response.setName("User Name");
        return response;
    }
}
```

**LoginRequest.java:**
```java
public class LoginRequest {
    private String email;
    private String password;
    private String role;
    // getters and setters
}
```

**LoginResponse.java:**
```java
public class LoginResponse {
    private String email;
    private String role;
    private String name;
    // getters and setters
}
```

## 3. Run Both Servers

**Terminal 1 - Spring Boot:**
```bash
# In Eclipse: Right-click project -> Run As -> Spring Boot App
# Runs on: http://localhost:8080
```

**Terminal 2 - React:**
```bash
npm run dev
# Runs on: http://localhost:5173
```

## 4. Test Connection

1. Open http://localhost:5173
2. Click Login
3. Enter any email/password
4. Check browser console (F12) -> Network tab
5. You should see API call to http://localhost:8080/api/auth/login

## Required Endpoints

Your Spring Boot needs these endpoints:

```
POST   /api/auth/login
POST   /api/auth/signup
GET    /api/student/projects
POST   /api/student/projects
GET    /api/teacher/projects
GET    /api/admin/users
GET    /api/admin/projects/pending
```

## Change Backend URL

If your Spring Boot runs on different port, edit `src/api.js`:

```javascript
const API_BASE_URL = 'http://localhost:YOUR_PORT/api';
```

Done! Your frontend will now call your Spring Boot backend.
