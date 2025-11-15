# CLAUDE.md - AI Assistant Guide for Alten E-Commerce Backend

> **Author**: Babacar NDIAYE
> **Last Updated**: 2025-11-15
> **Purpose**: Comprehensive guide for AI assistants working with this Spring Boot e-commerce API

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Technology Stack](#technology-stack)
3. [Architecture & Structure](#architecture--structure)
4. [Coding Conventions](#coding-conventions)
5. [Key Components](#key-components)
6. [Development Workflows](#development-workflows)
7. [Testing Strategy](#testing-strategy)
8. [Security Implementation](#security-implementation)
9. [Database Management](#database-management)
10. [API Documentation](#api-documentation)
11. [Common Tasks](#common-tasks)
12. [Important Guidelines](#important-guidelines)

---

## Project Overview

This is a **RESTful API** for an e-commerce platform built with **Spring Boot 3.4.5** and **Java 21**. The API provides comprehensive functionality for managing products, user authentication, shopping carts, and wishlists.

### Key Features
- **Product Management**: Full CRUD operations with role-based access
- **Authentication & Authorization**: JWT-based security with admin and user roles
- **Shopping Cart**: Add, update, remove items with quantity management
- **Wishlist**: Save and manage favorite products
- **Interactive Documentation**: Swagger UI for API testing
- **Database Migrations**: Flyway for version-controlled schema management

### Base Configuration
- **Server Port**: 8080
- **Context Path**: `/api`
- **Base Package**: `sn.babacar.alten.test`
- **Database**: PostgreSQL (`alten_test_db`)
- **Swagger UI**: `http://localhost:8080/api/swagger-ui/index.html`

---

## Technology Stack

### Core Framework
- **Java 21** (LTS version with modern features)
- **Spring Boot 3.4.5**
- **Spring Data JPA** (with Hibernate)
- **Spring Security 6.4.4**
- **Spring Web** (REST endpoints)

### Data & Persistence
- **PostgreSQL** (production database)
- **Flyway** (database migrations)
- **Hibernate** (ORM with snake_case naming strategy disabled)

### Security
- **JWT (JSON Web Tokens)** - `io.jsonwebtoken` v0.11.5
- **BCrypt** (password hashing)

### Code Quality & Productivity
- **Lombok** (reduce boilerplate code)
- **MapStruct 1.5.5.Final** (object-to-object mapping)
- **SpringDoc OpenAPI 2.8.0** (Swagger documentation)

### Testing
- **JUnit 5** (unit tests)
- **Mockito** (mocking framework)
- **TestContainers** (integration tests with PostgreSQL 16.3-alpine)

### Build Tool
- **Maven 3.8+** (dependency management)

---

## Architecture & Structure

### Project Structure

```
src/
├── main/
│   ├── java/sn/babacar/alten/test/
│   │   ├── Application.java                  # Main Spring Boot application
│   │   ├── config/                           # Configuration classes
│   │   │   ├── OpenApiConfig.java            # Swagger/OpenAPI configuration
│   │   │   └── security/                     # Security-related configurations
│   │   │       ├── SecurityConfig.java       # Main security configuration
│   │   │       ├── JwtRequestFilter.java     # JWT authentication filter
│   │   │       ├── JwtUtil.java              # JWT token utilities
│   │   │       ├── CustomAuthenticationEntryPoint.java
│   │   │       └── CustomAccessDenied.java   # Access denied handler
│   │   ├── controller/                       # REST endpoints
│   │   │   └── v1/                           # API version 1
│   │   │       ├── AuthController.java       # Authentication endpoints
│   │   │       ├── ProductController.java    # Product CRUD
│   │   │       ├── CartController.java       # Cart management
│   │   │       └── WishlistController.java   # Wishlist management
│   │   ├── dtos/                             # Data Transfer Objects
│   │   │   ├── ProductDTO.java
│   │   │   ├── UserDTO.java
│   │   │   ├── CartDTO.java
│   │   │   ├── CartItemDTO.java
│   │   │   └── WishlistDTO.java
│   │   ├── entities/                         # JPA entities
│   │   │   ├── Product.java
│   │   │   ├── User.java
│   │   │   ├── Cart.java
│   │   │   ├── CartItem.java
│   │   │   └── Wishlist.java
│   │   ├── exception/                        # Exception handling
│   │   │   ├── ApiExceptionHandler.java      # Global exception handler
│   │   │   ├── CustomException.java          # Custom business exception
│   │   │   ├── NotFoundException.java
│   │   │   └── UnAuthorizedException.java
│   │   ├── repositories/                     # Spring Data repositories
│   │   │   ├── ProductRepository.java
│   │   │   ├── UserRepository.java
│   │   │   ├── CartRepository.java
│   │   │   └── WishlistRepository.java
│   │   ├── request/                          # Request payload objects
│   │   │   └── LoginRequest.java
│   │   ├── response/                         # Response payload objects
│   │   │   ├── CustomResponse.java           # Standard API response wrapper
│   │   │   └── TokenResponse.java
│   │   ├── services/                         # Service interfaces
│   │   │   ├── ProductService.java
│   │   │   ├── UserService.java
│   │   │   ├── CartService.java
│   │   │   ├── WishlistService.java
│   │   │   ├── impl/                         # Service implementations
│   │   │   │   ├── ProductServiceImpl.java
│   │   │   │   ├── UserServiceImpl.java
│   │   │   │   ├── CartServiceImpl.java
│   │   │   │   └── WishlistServiceImpl.java
│   │   │   └── mapper/                       # MapStruct mappers
│   │   │       ├── ProductMapper.java
│   │   │       ├── UserMapper.java
│   │   │       ├── CartMapper.java
│   │   │       └── WishlistMapper.java
│   │   └── util/                             # Utility classes
│   │       └── Constants.java                # Application constants
│   └── resources/
│       ├── application.yml                   # Main configuration
│       └── db/migration/                     # Flyway migrations
│           ├── V1.0.0__init.sql
│           ├── V1.2.0__create_tables_cart_and cart_items.sql
│           └── V1.3.0__create_table_wishlist.sql
└── test/
    └── java/sn/babacar/alten/test/
        ├── integration/                      # Integration tests
        │   └── ProductApiApplicationTests.java
        ├── services/                         # Unit tests
        │   ├── ProductServiceUnitTests.java
        │   └── UserServiceUnitTests.java
        └── util/                             # Test utilities
            ├── TestUtil.java
            └── testcontainer/
                └── PostgresTestContainerInitializer.java
```

### Architectural Layers

1. **Controller Layer** (`controller/v1/`)
   - Handles HTTP requests/responses
   - Validates input via annotations
   - Returns `CustomResponse` wrapper objects
   - Uses OpenAPI annotations for documentation

2. **Service Layer** (`services/` and `services/impl/`)
   - Contains business logic
   - Interface-based design for testability
   - Transactional operations (`@Transactional`)
   - Throws `CustomException` for error handling

3. **Repository Layer** (`repositories/`)
   - Spring Data JPA interfaces
   - Custom query methods following naming conventions
   - No boilerplate SQL for basic CRUD

4. **Entity Layer** (`entities/`)
   - JPA entities with Lombok annotations
   - Automatic timestamp management (`@PrePersist`, `@PreUpdate`)
   - Bidirectional relationships where needed

5. **DTO Layer** (`dtos/`)
   - Data Transfer Objects for API contracts
   - Mapped via MapStruct
   - Separates internal model from external API

---

## Coding Conventions

### General Principles

1. **Package Naming**: Use lowercase, reverse domain notation
   - Example: `sn.babacar.alten.test.controller.v1`

2. **Class Naming**:
   - Controllers: `*Controller` (e.g., `ProductController`)
   - Services: `*Service` interface, `*ServiceImpl` implementation
   - Repositories: `*Repository`
   - Entities: Singular noun (e.g., `Product`, `User`)
   - DTOs: `*DTO`
   - Mappers: `*Mapper`

3. **Method Naming**:
   - CRUD operations: `create*`, `get*`, `getAll*`, `update*`, `delete*`
   - Repository queries: Follow Spring Data naming (e.g., `findByEmail`, `existsByCode`)
   - Boolean methods: `is*`, `has*`, `exists*`

### Lombok Usage

Use Lombok to reduce boilerplate code:

```java
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Slf4j  // For logging
@RequiredArgsConstructor  // For dependency injection
```

**IMPORTANT**:
- For DTOs, use `@Data` (combines @Getter, @Setter, @ToString, @EqualsAndHashCode)
- For entities, use separate `@Getter` and `@Setter` to avoid issues with lazy loading
- For services/controllers, use `@RequiredArgsConstructor` with `final` fields for constructor injection

### Entity Conventions

```java
@Entity
@Table(name = "products")
@Getter
@Setter
@AllArgsConstructor
@NoArgsConstructor
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "created_at")
    private LocalDateTime createdAt;

    @Column(name = "updated_at")
    private LocalDateTime updatedAt;

    @PrePersist
    protected void onCreate() {
        this.createdAt = LocalDateTime.now();
        this.updatedAt = LocalDateTime.now();
    }

    @PreUpdate
    protected void onUpdate() {
        this.updatedAt = LocalDateTime.now();
    }
}
```

**Key Points**:
- Use `@PrePersist` and `@PreUpdate` for automatic timestamp management
- Column names use snake_case (e.g., `created_at`, `inventory_status`)
- Enums stored as strings with `@Enumerated(EnumType.STRING)`
- No explicit table naming strategy override (uses `PhysicalNamingStrategyStandardImpl`)

### Service Layer Pattern

```java
@Service
@Slf4j
@RequiredArgsConstructor
public class ProductServiceImpl implements ProductService {

    private final ProductRepository productRepository;
    private final ProductMapper productMapper;

    @Override
    @Transactional(rollbackFor = Exception.class)
    public ProductDTO createProduct(ProductDTO productDTO) throws CustomException {
        // 1. Input validation
        if (productDTO == null) {
            throw new CustomException(
                new IllegalArgumentException("Product data is required"),
                Constants.PRODUCT_POST_FAILURE_ILLEGAL_ARGUMENT
            );
        }

        // 2. Business logic
        log.info("Creating new product: {}", productDTO);

        try {
            // 3. Perform operation
            Product product = productMapper.toEntity(productDTO);
            Product savedProduct = productRepository.save(product);
            return productMapper.toDto(savedProduct);
        } catch (CustomException e) {
            throw e;  // Re-throw custom exceptions
        } catch (Exception e) {
            throw new CustomException(e, Constants.PRODUCT_POST_FAILURE);
        }
    }
}
```

**Key Points**:
- Use `@Transactional(rollbackFor = Exception.class)` for write operations
- Use `@Transactional(readOnly = true)` for read operations
- Always validate inputs first
- Use constants for error messages
- Log important operations
- Catch and wrap exceptions in `CustomException`

### Controller Pattern

```java
@RestController
@RequestMapping("/v1/products")
@RequiredArgsConstructor
@Tag(name = "Products", description = "API pour la gestion des produits")
public class ProductController {

    private final ProductService productService;

    @Operation(summary = "Créer un nouveau produit")
    @ApiResponses(value = {
        @ApiResponse(responseCode = "201", description = "Produit créé avec succès"),
        @ApiResponse(responseCode = "400", description = "Données invalides")
    })
    @PostMapping
    public ResponseEntity<CustomResponse> createProduct(
        @Parameter(description = "Données du produit", required = true)
        @RequestBody ProductDTO productDTO) throws CustomException {

        ProductDTO createdProduct = productService.createProduct(productDTO);
        return ResponseEntity.status(HttpStatus.CREATED)
            .body(new CustomResponse(
                Constants.Message.USER_CREATED_BODY,
                Constants.Status.CREATED,
                Constants.PRODUCT_POST_SUCCESS,
                createdProduct
            ));
    }
}
```

**Key Points**:
- Always return `ResponseEntity<CustomResponse>`
- Use OpenAPI annotations (@Operation, @ApiResponses, @Parameter)
- Use appropriate HTTP status codes
- Delegate all logic to services
- Use constructor injection with `@RequiredArgsConstructor`

### MapStruct Mapper Pattern

```java
@Mapper(
    componentModel = "spring",
    nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE
)
public interface ProductMapper {

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    @Mapping(target = "updatedAt", ignore = true)
    Product toEntity(ProductDTO dto);

    ProductDTO toDto(Product entity);

    @BeanMapping(nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE)
    void updateProductFromDto(ProductDTO dto, @MappingTarget Product entity);
}
```

**Key Points**:
- Use `componentModel = "spring"` for Spring bean registration
- Ignore auto-managed fields (id, timestamps) when mapping to entity
- Use `IGNORE` strategy for null values to support partial updates
- Provide update methods for PATCH operations

### Exception Handling

```java
// Custom exception with code message
throw new CustomException(
    new EntityNotFoundException("Product not found"),
    Constants.PRODUCT_GET_FAILURE_NOT_FOUND
);

// Types of wrapped exceptions:
// - EntityNotFoundException → 404 NOT_FOUND
// - EntityExistsException → 409 CONFLICT
// - IllegalArgumentException → 400 BAD_REQUEST
// - UnAuthorizedException → 401 UNAUTHORIZED
```

### Response Format

All API responses follow this structure:

```json
{
  "status": "Success",
  "statusCode": 200,
  "message": "Product(s) retrieved successfully",
  "data": { ... }
}
```

---

## Key Components

### Authentication & Authorization

**Admin Account**:
- Email: `admin@admin.com`
- Password: `admin123`
- Role: ADMIN (can create, update, delete products)

**JWT Configuration**:
- Token expiry: 1 hour
- Header: `Authorization: Bearer <token>`
- Filter: `JwtRequestFilter` (executes before `UsernamePasswordAuthenticationFilter`)

**Security Rules**:
- **Whitelisted** (no auth required):
  - `/account` (registration)
  - `/token` (login)
  - `/v1/public/**`
  - Swagger endpoints (`/swagger-ui/**`, `/v3/api-docs/**`)
- **Authenticated** (any logged-in user):
  - `GET /v1/products/**`
  - `/v1/cart/**`
  - `/v1/wishlist/**`
- **Admin only**:
  - `POST /v1/products`
  - `PATCH /v1/products/**`
  - `DELETE /v1/products/**`

### Database Schema

**Naming Convention**: snake_case for all column names

**Core Tables**:

1. **products**
   - Primary key: `id` (SERIAL)
   - Unique constraint: `code`
   - Enum: `inventory_status` (INSTOCK, LOWSTOCK, OUTOFSTOCK)
   - Timestamps: `created_at`, `updated_at`

2. **users**
   - Primary key: `id` (SERIAL)
   - Unique constraint: `email`
   - Password: BCrypt hashed
   - Timestamps: `created_at`, `updated_at`

3. **cart** & **cart_items**
   - One-to-many relationship
   - User has one cart
   - Cart has many items

4. **wishlist**
   - Many-to-many between users and products
   - Tracks user's favorite products

### Constants Management

All constants are centralized in `util/Constants.java`:

```java
// Success messages
Constants.PRODUCT_POST_SUCCESS
Constants.PRODUCT_GET_SUCCESS

// Error messages
Constants.PRODUCT_GET_FAILURE_NOT_FOUND
Constants.PRODUCT_POST_FAILURE_ENTITY_EXIST

// Status codes
Constants.Status.OK  // 200
Constants.Status.CREATED  // 201
Constants.Status.BAD_REQUEST  // 400
Constants.Status.NOT_FOUND  // 404

// Message templates
Constants.Message.SUCCESS_BODY  // "Success"
Constants.Message.NOT_FOUND_BODY  // "Not Found"
```

**IMPORTANT**: Always use constants instead of hardcoded strings for consistency.

---

## Development Workflows

### Building & Running

```bash
# Clean and install dependencies
mvn clean install

# Run the application
mvn spring-boot:run

# Skip tests during build
mvn clean install -DskipTests

# Run tests only
mvn test
```

### Database Setup

1. **Create PostgreSQL database**:
   ```sql
   CREATE DATABASE alten_test_db;
   ```

2. **Configure connection** in `application.yml`:
   ```yaml
   spring:
     datasource:
       url: jdbc:postgresql://localhost:5432/alten_test_db
       username: terranga
       password: terranga
   ```

3. **Flyway automatically runs migrations** on startup

### Creating a New Feature

Follow this workflow when adding new functionality:

1. **Create/Update Entity** (`entities/`)
   - Add JPA annotations
   - Include `@PrePersist` and `@PreUpdate` for timestamps
   - Define relationships if needed

2. **Create Flyway Migration** (`resources/db/migration/`)
   - Naming: `V{version}__{description}.sql`
   - Example: `V1.4.0__create_table_orders.sql`

3. **Create DTO** (`dtos/`)
   - Mirror entity fields needed for API
   - Use `@Data` for DTOs

4. **Create MapStruct Mapper** (`services/mapper/`)
   - Interface with `@Mapper(componentModel = "spring")`
   - Methods: `toEntity()`, `toDto()`, `update*()`

5. **Create Repository** (`repositories/`)
   - Interface extending `JpaRepository<Entity, Long>`
   - Add custom query methods if needed

6. **Create Service Interface & Implementation** (`services/` and `services/impl/`)
   - Define business logic
   - Use `@Transactional` appropriately
   - Handle exceptions with `CustomException`
   - Add logging

7. **Create Controller** (`controller/v1/`)
   - Map endpoints with `@RequestMapping`
   - Add OpenAPI documentation
   - Return `CustomResponse` wrapper

8. **Add Constants** (`util/Constants.java`)
   - Success/failure messages
   - Use in service and controller

9. **Write Tests**
   - Unit tests for services (`test/services/`)
   - Integration tests for controllers (`test/integration/`)

### Adding a New Migration

```sql
-- File: V1.4.0__create_table_orders.sql
CREATE TABLE IF NOT EXISTS orders (
    id SERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    total_amount NUMERIC(10, 2) NOT NULL,
    status VARCHAR(20) CHECK (status IN ('PENDING', 'COMPLETED', 'CANCELLED')),
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

**Naming Convention**: `V{major}.{minor}.{patch}__{description}.sql`

**IMPORTANT**: Never modify existing migrations. Always create new ones.

---

## Testing Strategy

### Unit Tests

Located in `test/services/`:

```java
@ExtendWith(MockitoExtension.class)
class ProductServiceUnitTests {

    @Mock
    private ProductRepository productRepository;

    @Mock
    private ProductMapper productMapper;

    @InjectMocks
    private ProductServiceImpl productService;

    @Test
    void testCreateProduct_Success() {
        // Test implementation
    }
}
```

**Key Points**:
- Use `@ExtendWith(MockitoExtension.class)` for Mockito
- Mock all dependencies with `@Mock`
- Inject mocks with `@InjectMocks`
- Test both success and failure scenarios

### Integration Tests

Located in `test/integration/`:

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ContextConfiguration(initializers = PostgresTestContainerInitializer.class)
class ProductApiApplicationTests {

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void testGetAllProducts() {
        // Integration test with real database
    }
}
```

**Key Points**:
- Use TestContainers for PostgreSQL (postgres:16.3-alpine)
- Test full request/response cycle
- Verify database state changes
- Test security/authentication flows

### Running Tests

```bash
# All tests
mvn test

# Specific test class
mvn test -Dtest=ProductServiceUnitTests

# Integration tests only
mvn test -Dtest=*ApplicationTests
```

---

## Security Implementation

### JWT Flow

1. **User Registration** (`POST /account`):
   - Password hashed with BCrypt
   - User saved to database

2. **Login** (`POST /token`):
   - Validate credentials
   - Generate JWT token (1 hour expiry)
   - Return token in response

3. **Authenticated Requests**:
   - Client sends: `Authorization: Bearer <token>`
   - `JwtRequestFilter` validates token
   - Extracts user email and sets authentication context

### Role-Based Access

Only the admin user (`admin@admin.com`) has the ADMIN role:

```java
// In SecurityConfig.java
authorize.requestMatchers(HttpMethod.POST, "/v1/products").hasRole("ADMIN");
authorize.requestMatchers(HttpMethod.PATCH, "/v1/products/**").hasRole("ADMIN");
authorize.requestMatchers(HttpMethod.DELETE, "/v1/products/**").hasRole("ADMIN");
```

**Role Determination**: Based on email address in `JwtUtil` and `JwtRequestFilter`.

### CORS Configuration

```yaml
# application.yml
alten:
  endpoints:
    frontend: ${FRONTEND_URL:http://localhost:4200, http://localhost:3000}
```

Configure allowed origins via environment variable or use defaults.

---

## Database Management

### Flyway Migrations

**Configuration** (`application.yml`):
```yaml
spring:
  flyway:
    enabled: true
    baseline-on-migrate: true
    locations: classpath:db/migration
```

**Migration Files** (`resources/db/migration/`):
- `V1.0.0__init.sql` - Initial schema (products, users, admin user)
- `V1.2.0__create_tables_cart_and cart_items.sql`
- `V1.3.0__create_table_wishlist.sql`

**Best Practices**:
- Never modify existing migrations
- Use semantic versioning: V{major}.{minor}.{patch}
- Include descriptive names
- Add rollback scripts if needed (separate file)

### JPA Configuration

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: none  # Let Flyway manage schema
      naming:
        physical-strategy: org.hibernate.boot.model.naming.PhysicalNamingStrategyStandardImpl
    show-sql: false  # Set to true for debugging
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
        format_sql: true
```

**IMPORTANT**: Always use `ddl-auto: none` in production. Flyway handles schema changes.

---

## API Documentation

### Swagger/OpenAPI

Access at: `http://localhost:8080/api/swagger-ui/index.html`

**Configuration** (`config/OpenApiConfig.java`):
- Title, version, description
- Security schemes (JWT bearer token)
- Contact information

### Using Swagger UI

1. **Test Public Endpoints**:
   - No authentication needed
   - Try `GET /v1/products`

2. **Test Protected Endpoints**:
   - Login via `POST /token` with admin credentials
   - Copy the JWT token from response
   - Click "Authorize" button (top right)
   - Enter: `Bearer <your-token>`
   - Now you can test all endpoints

### API Versioning

All endpoints use `/v1/` prefix:
- `/v1/products`
- `/v1/cart`
- `/v1/wishlist`

Future versions can be added as `/v2/`, etc.

---

## Common Tasks

### Adding a New Endpoint

1. **Add method to service interface**:
   ```java
   // ProductService.java
   List<ProductDTO> searchProducts(String keyword) throws CustomException;
   ```

2. **Implement in service**:
   ```java
   // ProductServiceImpl.java
   @Override
   @Transactional(readOnly = true)
   public List<ProductDTO> searchProducts(String keyword) throws CustomException {
       // Implementation
   }
   ```

3. **Add repository method if needed**:
   ```java
   // ProductRepository.java
   List<Product> findByNameContainingIgnoreCase(String keyword);
   ```

4. **Add controller endpoint**:
   ```java
   // ProductController.java
   @GetMapping("/search")
   public ResponseEntity<CustomResponse> searchProducts(
       @RequestParam String keyword) throws CustomException {
       // Implementation
   }
   ```

5. **Add constants**:
   ```java
   // Constants.java
   public static final String PRODUCT_SEARCH_SUCCESS = "Products search completed";
   ```

### Modifying Existing Functionality

1. **Identify the layer** (controller, service, repository)
2. **Update service implementation** first
3. **Update tests** to cover new behavior
4. **Update controller** if API contract changes
5. **Update Swagger annotations** if needed
6. **Run tests**: `mvn test`

### Adding a New Entity Relationship

1. **Update entities** with JPA annotations:
   ```java
   @OneToMany(mappedBy = "product", cascade = CascadeType.ALL)
   private List<Review> reviews;
   ```

2. **Create migration**:
   ```sql
   ALTER TABLE reviews ADD COLUMN product_id BIGINT;
   ALTER TABLE reviews ADD FOREIGN KEY (product_id) REFERENCES products(id);
   ```

3. **Update DTOs and mappers**
4. **Test thoroughly** (unit + integration)

---

## Important Guidelines

### For AI Assistants Working on This Codebase

#### DO:

1. **Follow Existing Patterns**:
   - Use the same structure for controllers, services, repositories
   - Follow naming conventions consistently
   - Use existing exception handling patterns

2. **Use Constants**:
   - Never hardcode messages or status codes
   - Add new constants to `Constants.java`

3. **Write Tests**:
   - Add unit tests for new services
   - Add integration tests for new endpoints
   - Ensure existing tests still pass

4. **Document APIs**:
   - Add OpenAPI annotations to all endpoints
   - Provide clear descriptions and examples
   - Document request/response schemas

5. **Handle Errors Properly**:
   - Validate all inputs
   - Use `CustomException` with appropriate error codes
   - Log errors at appropriate levels

6. **Use Transactions**:
   - `@Transactional(rollbackFor = Exception.class)` for writes
   - `@Transactional(readOnly = true)` for reads
   - Consider transaction boundaries carefully

7. **Maintain Database Migrations**:
   - Create new Flyway migrations for schema changes
   - Never modify existing migrations
   - Use semantic versioning

8. **Respect Security**:
   - Protect sensitive endpoints
   - Use role-based access where appropriate
   - Never log passwords or tokens

#### DON'T:

1. **Don't Modify Existing Migrations**:
   - Always create new ones
   - Existing migrations may have run in production

2. **Don't Skip Tests**:
   - Tests ensure code quality
   - They document expected behavior
   - They prevent regressions

3. **Don't Hardcode Values**:
   - Use configuration files
   - Use constants
   - Use environment variables for sensitive data

4. **Don't Break API Contracts**:
   - Keep backward compatibility
   - Version endpoints if breaking changes needed
   - Document deprecations

5. **Don't Bypass Security**:
   - Don't add endpoints to whitelist without reason
   - Don't disable CSRF without understanding implications
   - Don't expose sensitive data in responses

6. **Don't Use `ddl-auto`**:
   - Let Flyway manage schema
   - `ddl-auto: none` must stay in production

7. **Don't Log Sensitive Data**:
   - No passwords, tokens, or personal data
   - Use appropriate log levels

8. **Don't Ignore Lombok**:
   - Use it to reduce boilerplate
   - But understand what it generates

### Code Review Checklist

Before submitting changes, verify:

- [ ] Code follows existing patterns and conventions
- [ ] All constants are defined in `Constants.java`
- [ ] OpenAPI annotations are complete
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated (if needed)
- [ ] All tests pass (`mvn test`)
- [ ] No hardcoded values
- [ ] Proper exception handling
- [ ] Transactions used correctly
- [ ] Security rules respected
- [ ] Flyway migration created (if schema changed)
- [ ] No sensitive data logged
- [ ] Code compiles without warnings
- [ ] Swagger UI works correctly

### Debugging Tips

1. **Enable SQL Logging**:
   ```yaml
   spring:
     jpa:
       show-sql: true
   ```

2. **Check Logs**:
   - Application logs show DEBUG level for `sn.babacar.alten.test`
   - Spring Security logs at DEBUG level

3. **Use Swagger UI**:
   - Test endpoints interactively
   - Verify request/response formats

4. **Check Database**:
   ```sql
   -- View migration history
   SELECT * FROM flyway_schema_history;

   -- Check data
   SELECT * FROM products;
   ```

5. **Common Issues**:
   - **401 Unauthorized**: Token missing or invalid
   - **403 Forbidden**: User lacks required role
   - **409 Conflict**: Unique constraint violation
   - **404 Not Found**: Entity doesn't exist

### Performance Considerations

1. **Use Pagination** for large datasets:
   - `CustomResponse` supports `Page<>` objects
   - Automatically converts to paginated response

2. **Lazy Loading**:
   - Be aware of N+1 query problems
   - Use `@EntityGraph` or JOIN FETCH when needed

3. **Caching** (not yet implemented):
   - Consider adding Spring Cache for frequently accessed data
   - Product catalog is a good candidate

4. **Connection Pooling**:
   - HikariCP is default (included with Spring Boot)
   - Monitor connection usage in production

---

## Project-Specific Notes

### French Language

- **Swagger descriptions** are in French
- **Log messages** are in French
- **Comments** may be in French
- **Error messages** (Constants) are in English for consistency

When adding new features, follow the existing language convention for that component.

### Admin User

The admin user is created via migration (`V1.0.0__init.sql`):
- Email: `admin@admin.com`
- Password: `admin123` (hashed: `$2a$10$d.vAIF./.UPmhoYh5OQyVO0UkpGCFto6jJShY/WdloWfSrDkEsK2O`)

**IMPORTANT**: In production, change this password immediately and use environment variables.

### Frontend Integration

The API is designed to work with a frontend application:
- CORS configured for `http://localhost:4200` (Angular) and `http://localhost:3000` (React)
- JWT token should be stored securely on client side
- Use `Authorization: Bearer <token>` header for all protected requests

### Postman Collection

A Postman collection is available in `postman-doc/Babacar Alten Test.json`:
- Import into Postman for API testing
- Pre-configured endpoints and examples
- Environment variables for base URL and token

---

## Quick Reference

### Common Commands

```bash
# Build
mvn clean install

# Run
mvn spring-boot:run

# Test
mvn test

# Skip tests
mvn clean install -DskipTests

# Run specific test
mvn test -Dtest=ProductServiceUnitTests

# Clean target directory
mvn clean
```

### Important URLs

- **API Base**: `http://localhost:8080/api`
- **Swagger UI**: `http://localhost:8080/api/swagger-ui/index.html`
- **API Docs JSON**: `http://localhost:8080/api/v3/api-docs`

### Key Files

- **Main Config**: `src/main/resources/application.yml`
- **Security**: `src/main/java/sn/babacar/alten/test/config/security/SecurityConfig.java`
- **Constants**: `src/main/java/sn/babacar/alten/test/util/Constants.java`
- **Exception Handler**: `src/main/java/sn/babacar/alten/test/exception/ApiExceptionHandler.java`

### Environment Variables

```bash
# Frontend URLs for CORS
export FRONTEND_URL=http://localhost:4200,http://localhost:3000

# Database (override application.yml)
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/alten_test_db
export SPRING_DATASOURCE_USERNAME=terranga
export SPRING_DATASOURCE_PASSWORD=terranga
```

---

## Conclusion

This guide provides comprehensive information for AI assistants to effectively work with this Spring Boot e-commerce backend. The codebase follows industry best practices, uses modern Java features, and maintains clear separation of concerns.

**Key Takeaways**:
- Follow existing patterns and conventions
- Use constants for all messages
- Write tests for all new code
- Document APIs with OpenAPI annotations
- Handle exceptions properly
- Respect security rules
- Use Flyway for database changes

For questions or clarifications, refer to the README.md or examine existing code for examples.

---

**Last Updated**: 2025-11-15
**Maintained by**: AI assistants working with this codebase
**Version**: 1.0.0
