**GitHub Repository:** https://github.com/Dipu22222/OPEN-BOOK-LONG-CT

# Spring Boot Cognitive Skills Assessment

Assumes Spring Boot 3.x (`jakarta.*` packages). Imports are shortened in some snippets.

---

## Q1. Framework Basics (Main Class)

**Errors**
1. `@SpringBootApplication` is missing, so there is no auto-configuration or component scanning.
2. `SpringApplication` is not imported, so the code does not compile.
3. `args` is not passed to `run()`, so command-line arguments are ignored.

**Why it fails:** After adding the import, Spring would treat the class as a plain source with no Boot configuration. Your beans are not discovered, and a web application cannot start its embedded server.

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

## Q2. Annotation: Stereotypes

**Errors**
1. `OrderService` is a service but is annotated `@Repository`. It should be `@Service`.
2. `OrderRepository` has no stereotype annotation, so it is not registered as a bean. Injection fails with `NoSuchBeanDefinitionException` (wrapped in `UnsatisfiedDependencyException`).

```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

## Q3. Dependency Injection

**Error:** A `NullPointerException` occurs at startup, reported inside a `BeanCreationException`. Field injection happens *after* the constructor runs, so `gateway` is still `null` when `gateway.init()` is called.

**Fix 1: Constructor injection**
```java
@Service
public class PaymentService {
    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        gateway.init();
    }
}
```

**Fix 2: Lifecycle callback**
```java
@Service
public class PaymentService {
    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void init() {
        gateway.init();
    }
}
```

`PaymentGateway` must also be a Spring bean.

## Q4. Dependency Injection: Ambiguity

**Exception:** `NoUniqueBeanDefinitionException` (wrapped in `UnsatisfiedDependencyException`).

**Cause:** Two beans implement `Notifier`, and Spring cannot decide which one to inject.

**Fix 1: `@Primary`**
```java
@Primary
@Component
public class EmailNotifier implements Notifier {
    public void send(String msg) { /* email */ }
}
```

**Fix 2: `@Qualifier`**
```java
public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
    this.notifier = notifier;
}
```

## Q5. IoC: Bean Configuration

**Violation:** `ReportService` creates the configuration object itself with `new AppConfig()` instead of receiving the `DataSource` from the container.

**Why it matters:** A manually created `AppConfig` is not the container's proxied instance. Each call to `dataSource()` builds a new `HikariDataSource` and connection pool. That object is not managed by Spring, so it gets no injection or lifecycle handling and is not closed on shutdown.

```java
@Service
public class ReportService {
    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // use dataSource
    }
}
```

The `HikariDataSource` also has no JDBC URL or credentials. Either remove the custom bean and set `spring.datasource.url`, `username` and `password` in `application.properties`, or configure those values on the bean.

## Q6. JPA: Entity Mapping

**Errors**
1. The semicolon is missing after `private String email`.
2. There is no `@Id`, which every JPA entity requires.
3. The imports for `@Entity` and `@Column` are missing.

**Improvements:** Add `@GeneratedValue` and getters/setters.

```java
import jakarta.persistence.*;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private Integer age; // needed for Q7

    @Column(name = "email")
    private String email;

    public Student() {}

    // getters and setters
}
```

## Q7. JPA: Repository

**Errors**
1. It is declared as a `class`. It must be an `interface`.
2. `JpaRepository` needs two type arguments: entity type and ID type.
3. `findByNameAndAge` needs two parameters but has only one.
4. The entity must have an `age` property (the Q6 class originally had none).

`@Repository` is optional on a Spring Data interface.

```java
public interface StudentRepository extends JpaRepository<Student, Long> {
    List<Student> findByNameAndAge(String name, Integer age);
}
```

## Q8. JDBC

**Problems**
1. **SQL injection:** `city` is concatenated into the query.
2. **Resource leak:** `Connection`, `Statement` and `ResultSet` are never closed.

**Plain JDBC**
```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {
        ps.setString(1, city);
        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

**Spring `JdbcTemplate`**
```java
public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
        "SELECT name FROM users WHERE city = ?", String.class, city);
}
```

## Q9. REST API: Controller

**Errors**
1. `@Controller` without `@ResponseBody` treats the return value as a view, not JSON. Use `@RestController`.
2. `id` lacks `@PathVariable`, so `GET /api/users/5` does not bind `5` to it (`id` is `null`).
3. `user` lacks `@RequestBody`, so the JSON body of the POST is not read into the object.
4. Improvement: creation should return `201 Created`, and a missing user should return `404`.

This version assumes `findById` returns `User` or `null`.

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public ResponseEntity<User> getUser(@PathVariable Long id) {
        User user = userService.findById(id);
        return user == null
            ? ResponseEntity.notFound().build()
            : ResponseEntity.ok(user);
    }

    @PostMapping
    public ResponseEntity<User> create(@RequestBody User user) {
        return ResponseEntity.status(HttpStatus.CREATED)
                             .body(userService.save(user));
    }
}
```

## Q10. REST API: HTTP Semantics and Error Handling

**Problems**
1. `findById(id).get()` throws `NoSuchElementException` for a missing product, giving `500` instead of `404`.
2. `POST /delete/{id}` is not RESTful. Use `DELETE /api/products/{id}`.
3. Status codes are not meaningful. A successful delete should return `204 No Content`, and a missing product `404 Not Found`.

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {
    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                   .map(ResponseEntity::ok)
                   .orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```
