# Spring Boot CRUD Application with BCrypt Password Encoding & Spring Security

## Overview
A comprehensive Spring Boot application demonstrating **BCrypt password encoding**, **custom user management**, and **role-based security** with a relational database schema for authentication and authorization.

## Project Architecture

```
cruddemo/
├── entity/           # JPA Entity classes (Employee, User, Role)
├── dao/              # Data Access interfaces (EmployeeRepository, UserDao, RoleDao)
├── service/          # Business service interfaces and implementations
├── rest/             # REST Controller
├── security/         # Spring Security Configuration
└── application.properties
```

## Database Schema Design

### 1. **Employee Table** (Business Data)
```sql
CREATE TABLE employee (
    id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(255),
    last_name VARCHAR(255),
    email VARCHAR(255)
);
```

### 2. **Security Tables** (Authentication & Authorization)

**User Table**:
```sql
CREATE TABLE user (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(68) NOT NULL,      -- BCrypt encoded
    enabled BOOLEAN DEFAULT TRUE
);
```

**Role Table**:
```sql
CREATE TABLE role (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) UNIQUE NOT NULL   -- e.g., 'ROLE_EMPLOYEE'
);
```

**User-Role Join Table**:
```sql
CREATE TABLE users_roles (
    user_id BIGINT NOT NULL,
    role_id BIGINT NOT NULL,
    PRIMARY KEY (user_id, role_id),
    FOREIGN KEY (user_id) REFERENCES user(id),
    FOREIGN KEY (role_id) REFERENCES role(id)
);
```

## Entity Relationships

### 1. **Employee Entity** (Simple Entity)
```java
@Entity
@Table(name="employee")
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    
    private String firstName;
    private String lastName;
    private String email;
}
```

### 2. **User-Role Relationship** (Many-to-Many)
```java
@Entity
@Table(name = "user")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String userName;
    private String password;    // BCrypt encoded
    private boolean enabled;
    
    @ManyToMany(fetch = FetchType.EAGER, cascade = CascadeType.ALL)
    @JoinTable(name = "users_roles",
        joinColumns = @JoinColumn(name = "user_id"),
        inverseJoinColumns = @JoinColumn(name = "role_id"))
    private Collection<Role> roles;
}
```

```java
@Entity
@Table(name = "role")
public class Role {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;  // e.g., "ROLE_EMPLOYEE"
}
```

## Password Encoding with BCrypt

### 1. **BCrypt Configuration**
```java
@Configuration
public class DemoSecurityConfig {
    
    @Bean
    public BCryptPasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
    
    @Bean
    public DaoAuthenticationProvider authenticationProvider(UserService userService) {
        DaoAuthenticationProvider auth = new DaoAuthenticationProvider();
        auth.setUserDetailsService(userService);
        auth.setPasswordEncoder(passwordEncoder());  // Set BCrypt encoder
        return auth;
    }
}
```

### 2. **How BCrypt Works**
- **Algorithm**: Adaptive hash function based on Blowfish cipher
- **Salt**: Automatically generates and stores salt with each hash
- **Work Factor**: Configurable cost parameter (default: 10)
- **Output Format**: `$2a$10$...` where `2a` is version and `10` is cost factor

### 3. **Password Storage Format**
```
{bcrypt}$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy
```

## Custom UserDetailsService Implementation

### 1. **UserService Interface**
```java
public interface UserService extends UserDetailsService {
    User findByUserName(String userName);
}
```

### 2. **UserServiceImpl - Custom UserDetailsService**
```java
@Service
public class UserServiceImpl implements UserService {
    
    private UserDao userDao;
    private RoleDao roleDao;
    
    @Override
    public UserDetails loadUserByUsername(String userName) 
            throws UsernameNotFoundException {
        
        User user = userDao.findByUserName(userName);
        if (user == null) {
            throw new UsernameNotFoundException("Invalid username or password.");
        }
        
        return new org.springframework.security.core.userdetails.User(
            user.getUserName(), 
            user.getPassword(),  // BCrypt encoded password
            mapRolesToAuthorities(user.getRoles())  // Convert roles to authorities
        );
    }
    
    private Collection<? extends GrantedAuthority> 
            mapRolesToAuthorities(Collection<Role> roles) {
        
        return roles.stream()
            .map(role -> new SimpleGrantedAuthority(role.getName()))
            .collect(Collectors.toList());
    }
}
```

## Data Access Layer

### 1. **EmployeeRepository (Spring Data JPA)**
```java
public interface EmployeeRepository extends JpaRepository<Employee, Integer> {
    // CRUD operations automatically provided
}
```

### 2. **Custom DAO Implementation (Plain JPA)**
```java
@Repository
public class UserDaoImpl implements UserDao {
    
    private EntityManager entityManager;
    
    @Override
    public User findByUserName(String theUserName) {
        TypedQuery<User> theQuery = entityManager.createQuery(
            "from User where userName=:uName and enabled=true", User.class);
        theQuery.setParameter("uName", theUserName);
        
        try {
            return theQuery.getSingleResult();
        } catch (Exception e) {
            return null;
        }
    }
}
```

### 3. **RoleDao Implementation**
```java
@Repository
public class RoleDaoImpl implements RoleDao {
    
    @Override
    public Role findRoleByName(String theRoleName) {
        TypedQuery<Role> theQuery = entityManager.createQuery(
            "from Role where name=:roleName", Role.class);
        theQuery.setParameter("roleName", theRoleName);
        
        try {
            return theQuery.getSingleResult();
        } catch (Exception e) {
            return null;
        }
    }
}
```

## Spring Security Configuration

### 1. **SecurityFilterChain Configuration**
```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    
    http.authorizeHttpRequests(configurer ->
        configurer
            .requestMatchers(HttpMethod.GET, "/api/employees").hasRole("EMPLOYEE")
            .requestMatchers(HttpMethod.GET, "/api/employees/**").hasRole("EMPLOYEE")
            .requestMatchers(HttpMethod.POST, "/api/employees").hasRole("MANAGER")
            .requestMatchers(HttpMethod.PUT, "/api/employees").hasRole("MANAGER")
            .requestMatchers(HttpMethod.DELETE, "/api/employees/**").hasRole("ADMIN")
    );
    
    // HTTP Basic Authentication
    http.httpBasic(Customizer.withDefaults());
    
    // Disable CSRF for stateless REST API
    http.csrf(csrf -> csrf.disable());
    
    return http.build();
}
```

### 2. **DaoAuthenticationProvider Configuration**
```java
@Bean
public DaoAuthenticationProvider authenticationProvider(UserService userService) {
    DaoAuthenticationProvider auth = new DaoAuthenticationProvider();
    auth.setUserDetailsService(userService);     // Custom UserDetailsService
    auth.setPasswordEncoder(passwordEncoder());  // BCrypt PasswordEncoder
    return auth;
}
```

## Authentication Flow

### Step-by-Step Authentication Process:

1. **Client Request** with HTTP Basic Auth header
   ```
   Authorization: Basic am9objpmdW4xMjM=
   ```

2. **Spring Security Filter Chain** intercepts request

3. **DaoAuthenticationProvider** processes authentication:
    - Calls `UserService.loadUserByUsername("john")`
    - `UserServiceImpl` queries database for user
    - Maps database `Role` entities to Spring Security `GrantedAuthority`

4. **Password Verification**:
   ```java
   // Spring Security internally does:
   BCryptPasswordEncoder.matches("fun123", storedEncodedPassword);
   // Returns true if password matches
   ```

5. **Authentication Object Creation**:
   ```java
   Authentication authentication = new UsernamePasswordAuthenticationToken(
       userDetails, 
       null,  // credentials are cleared
       userDetails.getAuthorities()
   );
   ```

6. **Authorization Check**:
    - SecurityContextHolder stores authentication
    - SecurityFilterChain checks if user has required role

7. **Access Granted/Denied** based on authorization rules

## Role-Based Authorization Matrix

| Endpoint | HTTP Method | Required Role | Description |
|----------|-------------|---------------|-------------|
| `/api/employees` | GET | ROLE_EMPLOYEE | List all employees |
| `/api/employees/{id}` | GET | ROLE_EMPLOYEE | Get employee by ID |
| `/api/employees` | POST | ROLE_MANAGER | Create new employee |
| `/api/employees` | PUT | ROLE_MANAGER | Update employee |
| `/api/employees/{id}` | DELETE | ROLE_ADMIN | Delete employee |

## Password Management

### 1. **Creating BCrypt Passwords**
```java
// Programmatically encode passwords
BCryptPasswordEncoder encoder = new BCryptPasswordEncoder();
String rawPassword = "fun123";
String encodedPassword = encoder.encode(rawPassword);
// encodedPassword: {bcrypt}$2a$10$...

// Store encodedPassword in database
```

### 2. **Verifying Passwords**
```java
BCryptPasswordEncoder encoder = new BCryptPasswordEncoder();
boolean matches = encoder.matches("fun123", storedEncodedPassword);
// Returns true if password matches
```

### 3. **Password Strength Parameters**
- **Cost Factor**: 10 (2^10 = 1024 iterations)
- **Salt Length**: 16 bytes (included in hash)
- **Hash Length**: 60 characters

## Service Layer Implementation

### 1. **Employee Service**
```java
@Service
public class EmployeeServiceImpl implements EmployeeService {
    
    private EmployeeRepository employeeRepository;
    
    @Override
    @Transactional
    public Employee save(Employee theEmployee) {
        return employeeRepository.save(theEmployee);
    }
    
    @Override
    public Employee findById(int theId) {
        Optional<Employee> result = employeeRepository.findById(theId);
        return result.orElseThrow(() -> 
            new RuntimeException("Did not find employee id - " + theId)
        );
    }
}
```

### 2. **User Service**
```java
@Service
public class UserServiceImpl implements UserService {
    
    @Override
    public UserDetails loadUserByUsername(String userName) {
        User user = userDao.findByUserName(userName);
        if (user == null) {
            throw new UsernameNotFoundException("Invalid username or password.");
        }
        
        return new User(
            user.getUserName(),
            user.getPassword(),
            user.isEnabled(),
            true, true, true,  // accountNonExpired, credentialsNonExpired, accountNonLocked
            mapRolesToAuthorities(user.getRoles())
        );
    }
}
```

## REST API Endpoints

### Employee Controller
```java
@RestController
@RequestMapping("/api")
public class EmployeeRestController {
    
    @Autowired
    private EmployeeService employeeService;
    
    @GetMapping("/employees")
    public List<Employee> findAll() {
        return employeeService.findAll();
    }
    
    @PostMapping("/employees")
    public Employee addEmployee(@RequestBody Employee theEmployee) {
        theEmployee.setId(0);  // Force save as new entity
        return employeeService.save(theEmployee);
    }
    
    @DeleteMapping("/employees/{employeeId}")
    public String deleteEmployee(@PathVariable int employeeId) {
        employeeService.deleteById(employeeId);
        return "Deleted employee id - " + employeeId;
    }
}
```

## Database Population Script

```sql
-- Insert sample users with BCrypt encoded passwords (all passwords: fun123)
INSERT INTO user (username, password, enabled) VALUES
('john', '{bcrypt}$2a$10$qeS0HEh7urweMojsnwNAR.vcXJeXR1UcMRZ2WcGQl9YeuspUdgF.q', 1),
('mary', '{bcrypt}$2a$10$qeS0HEh7urweMojsnwNAR.vcXJeXR1UcMRZ2WcGQl9YeuspUdgF.q', 1),
('susan', '{bcrypt}$2a$10$qeS0HEh7urweMojsnwNAR.vcXJeXR1UcMRZ2WcGQl9YeuspUdgF.q', 1);

-- Insert roles
INSERT INTO role (name) VALUES
('ROLE_EMPLOYEE'),
('ROLE_MANAGER'),
('ROLE_ADMIN');

-- Assign roles to users
INSERT INTO users_roles (user_id, role_id) 
SELECT u.id, r.id FROM user u, role r 
WHERE u.username = 'john' AND r.name = 'ROLE_EMPLOYEE';

INSERT INTO users_roles (user_id, role_id) 
SELECT u.id, r.id FROM user u, role r 
WHERE u.username = 'mary' AND r.name IN ('ROLE_EMPLOYEE', 'ROLE_MANAGER');

INSERT INTO users_roles (user_id, role_id) 
SELECT u.id, r.id FROM user u, role r 
WHERE u.username = 'susan' AND r.name IN ('ROLE_EMPLOYEE', 'ROLE_MANAGER', 'ROLE_ADMIN');
```

## Testing the Application

### 1. **Test with cURL**
```bash
# Test authentication with different users
curl -u john:fun123 http://localhost:8080/api/employees
curl -u mary:fun123 -X POST http://localhost:8080/api/employees \
  -H "Content-Type: application/json" \
  -d '{"firstName":"John","lastName":"Doe","email":"john@example.com"}'
curl -u susan:fun123 -X DELETE http://localhost:8080/api/employees/1
```

### 2. **Test Password Encoding**
```java
// Unit test for password encoding
@Test
void testPasswordEncoding() {
    BCryptPasswordEncoder encoder = new BCryptPasswordEncoder();
    String rawPassword = "fun123";
    String encodedPassword = encoder.encode(rawPassword);
    
    assertTrue(encoder.matches(rawPassword, encodedPassword));
    assertFalse(encoder.matches("wrongpassword", encodedPassword));
}
```

## Security Best Practices Implemented

### 1. **Password Security**
- BCrypt with salt for password storage
- Configurable work factor (10 by default)
- No plain text passwords in database or logs

### 2. **Account Management**
- Enabled/disabled account status
- Role-based access control
- Principle of least privilege

### 3. **Database Security**
- Separate tables for users and roles
- Join table for many-to-many relationship
- Foreign key constraints

### 4. **Application Security**
- HTTP Basic Authentication
- CSRF disabled for stateless REST API
- Secure password transmission (Base64 encoded)

## Common Issues and Solutions

### 1. **Authentication Fails**
- Check if user is `enabled=true` in database
- Verify BCrypt prefix `{bcrypt}` in stored password
- Ensure role names start with `ROLE_` prefix

### 2. **Authorization Fails**
- Verify user has required role in `users_roles` table
- Check role name matches exactly (case-sensitive)
- Ensure `@PreAuthorize` or security config is correct

### 3. **Password Encoding Issues**
- Ensure using same BCrypt strength everywhere
- Verify password encoder bean is properly configured
- Check for multiple password encoder instances

## Performance Considerations

### 1. **BCrypt Work Factor**
- Higher work factor = more secure but slower
- Default (10) is balanced for most applications
- Consider increasing for highly sensitive applications

### 2. **Eager vs Lazy Loading**
```java
// Current: Eager loading for immediate role access
@ManyToMany(fetch = FetchType.EAGER)
private Collection<Role> roles;

// Alternative: Lazy loading with join fetch in query
@ManyToMany(fetch = FetchType.LAZY)
private Collection<Role> roles;
```

### 3. **Query Optimization**
- Add indexes on `user.username` and `role.name`
- Consider caching user details for frequently accessed users
- Use projection queries for authentication data only

## Extending the Application

### 1. **Add Password Reset Feature**
```java
@Service
public class PasswordService {
    
    @Autowired
    private BCryptPasswordEncoder passwordEncoder;
    
    public void resetPassword(String username, String newPassword) {
        User user = userDao.findByUserName(username);
        user.setPassword(passwordEncoder.encode(newPassword));
        userDao.save(user);
    }
}
```

### 2. **Add Account Locking**
```java
@Entity
@Table(name = "user")
public class User {
    // Add account locking fields
    private boolean accountNonLocked = true;
    private int failedAttempts = 0;
    private LocalDateTime lockTime;
    
    public void recordFailedLogin() {
        failedAttempts++;
        if (failedAttempts >= MAX_ATTEMPTS) {
            accountNonLocked = false;
            lockTime = LocalDateTime.now();
        }
    }
}
```

### 3. **Add Password Expiry**
```java
@Entity
@Table(name = "user")
public class User {
    private LocalDateTime passwordChangedDate;
    
    public boolean isPasswordExpired() {
        return passwordChangedDate
            .plusDays(90)
            .isBefore(LocalDateTime.now());
    }
}
```

This implementation provides a robust, production-ready security system with proper password encoding, role-based access control, and a scalable database schema for user management.