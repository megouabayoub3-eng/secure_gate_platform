# SmartGated Platform

Automated Secure Gated Platform for Residential Community

## Project Overview

SmartGated Platform is a comprehensive solution for managing residential communities with automated security features. The platform provides a centralized system for handling various aspects of community management including visitor access, facility reservations, incident reporting, shift management for security personnel, and communication between residents. Built with Spring Boot and Java, it follows modern architectural patterns and includes authentication, authorization, and integration with Firebase for notifications.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                      Presentation Layer                         │
├─────────────────────────────────────────────────────────────────┤
│ Controllers: Auth, User, Guest Request, Facility, Incident,     │
│             Reservation, Shift, Message, Post, Comment, etc.    │
│ Config: Security, Firebase, Swagger, Upload                     │
│ DTOs: Request/Response objects and Mappers                      │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Application Layer                          │
├─────────────────────────────────────────────────────────────────┤
│ Services: User, Guest Request, Facility, Incident, Reservation, │
│           Shift, Message, Email, JWT, FCM, File Storage, OTP    │
│ Usecases: Business logic implementations                        │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                       Domain Layer                              │
├─────────────────────────────────────────────────────────────────┤
│ Models: User, GuestRequest, Facility, Incident, Reservation,    │
│         Shift, Message, Post, Comment, Notification, Log, etc.  │
│ Enums: UserRole, GuestRequestStatus, IncidentStatus,            │
│        ReservationStatus, FacilitiesStatus                      │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Infrastructure Layer                          │
├─────────────────────────────────────────────────────────────────┤
│ Repositories: JPA repositories for all domain models            │
│ Database: PostgreSQL (with H2 for testing)                      │
│ External Services: Firebase Admin SDK, Email Service            │
└─────────────────────────────────────────────────────────────────┘
```

## Key Workflows

### 1. User Authentication Flow
```
User Login Request → Auth Controller → JWT Service → User Validation → Token Generation → Response
     ↓
JWT Filter → Token Validation → Security Context → Access Granted/Denied
```

### 2. Guest Request Process
```
Resident Creates Guest Request → Guest Request Controller → Guest Request Service → 
    ↓
Validate Request → Create Guest Request Entity → Send Notification → Store in DB → Notify Host
```

### 3. Facility Reservation Workflow
```
User Requests Reservation → Reservation Controller → Reservation Service → 
    ↓
Check Availability → Create Reservation Entity → Send Confirmation → Store in DB → Update Facility Status
```

### 4. Incident Reporting
```
User Reports Incident → Incident Controller → Incident Service → 
    ↓
Validate Report → Create Incident Entity → Send Notifications → Store in DB → Alert Management
```

## Project Structure

```
src/
├── main/
│   ├── java/com/smartgated/platform/
│   │   ├── PlatformApplication.java          # Main application class
│   │   ├── application/                      # Business logic layer
│   │   │   ├── service/                      # Service implementations
│   │   │   └── usecase/                      # Use case definitions
│   │   ├── core/                             # Core utilities
│   │   │   └── JwtAuthFilter.java            # JWT authentication filter
│   │   ├── domain/                           # Domain entities and enums
│   │   │   ├── model/                        # Domain models (users, facilities, incidents, etc.)
│   │   │   └── enums/                        # Enum definitions
│   │   ├── infrastructure/                   # Data access layer
│   │   │   └── repository/                   # JPA repositories
│   │   └── presentation/                     # API layer
│   │       ├── config/                       # Configuration classes
│   │       ├── controller/                   # REST controllers
│   │       └── dto/                          # Data transfer objects
│   └── resources/
│       ├── application.properties            # Application configuration
│       └── static/                           # Static assets
└── test/                                     # Test sources
```

### Key Packages:

- **application.service**: Contains all business logic implementations including user management, guest requests, facility reservations, incident reporting, etc.
- **domain.model**: Core domain entities like User, GuestRequest, Facility, Incident, Reservation, Shift, Message, Post, Comment
- **presentation.controller**: REST API endpoints organized by feature (authentication, users, facilities, incidents, etc.)
- **infrastructure.repository**: JPA repositories for database operations
- **presentation.dto**: Data Transfer Objects for API request/response handling

## Installation & Setup

### Prerequisites
- Java 17
- Maven 3.6+
- PostgreSQL (or H2 for development/testing)
- Firebase account for push notifications

### Steps
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd smartgated-platform
   ```

2. Configure environment variables in `application.properties`:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/smartgated_db
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   spring.jpa.hibernate.ddl-auto=update
   jwt.secret=your_jwt_secret_key
   firebase.config.path=/path/to/firebase-config.json
   ```

3. Build the project:
   ```bash
   mvn clean install
   ```

4. Run the application:
   ```bash
   mvn spring-boot:run
   ```

## Usage

### API Documentation
The API is documented using Swagger/OpenAPI and available at:
- Interactive UI: `http://localhost:8080/swagger-ui.html`
- API Documentation: `http://localhost:8080/api-docs`

### Common Endpoints
- **Authentication**: `POST /api/v1/auth/login`
- **User Profile**: `GET /api/v1/auth/me`
- **Guest Requests**: `POST /api/v1/guest-request`, `GET /api/v1/guest-request`
- **Facility Management**: `POST /api/v1/facilities`, `GET /api/v1/facilities`
- **Incident Reporting**: `POST /api/v1/incidents`, `GET /api/v1/incidents`
- **Reservations**: `POST /api/v1/reservations`, `GET /api/v1/reservations`

### Example API Calls
```bash
# User login
curl -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com", "password":"password"}'

# Get user profile
curl -X GET http://localhost:8080/api/v1/auth/me \
  -H "Authorization: Bearer <jwt_token>"

# Create a guest request
curl -X POST http://localhost:8080/api/v1/guest-request \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <jwt_token>" \
  -d '{"visitorName":"John Doe", "purpose":"Visit", "hostUserId":1}'
```

## Dependencies

### Core Frameworks
- **Spring Boot 4.0.2**: Web framework and dependency injection
- **Spring Security**: Authentication and authorization
- **Spring Data JPA**: Database access abstraction
- **Spring Mail**: Email functionality

### Security & Authentication
- **JSON Web Token (JWT)**: Stateless authentication with jjwt-api, jjwt-impl, jjwt-jackson
- **OAuth2 Resource Server**: For token validation

### Database
- **PostgreSQL Driver**: Production database connectivity
- **H2 Database**: In-memory database for testing

### External Services
- **Firebase Admin SDK**: Push notifications and cloud messaging
- **Lombok**: Reduces boilerplate code

### Documentation
- **SpringDoc OpenAPI**: API documentation generation

### Language Support
- **Kotlin Standard Library**: Additional language support alongside Java

## Contributing

### Development Standards
- Follow Java naming conventions (PascalCase for classes, camelCase for methods/variables)
- Use meaningful variable and method names
- Write Javadoc comments for public methods and classes
- Follow the existing code structure and architectural patterns
- Use Lombok annotations where appropriate to reduce boilerplate

### Code Organization
- Place business logic in the `application.service` package
- Keep controllers thin - delegate to services
- Store domain entities in `domain.model` and enums in `domain.enums`
- Use DTOs in `presentation.dto` for API request/response objects
- Implement data access in `infrastructure.repository`

### Testing
- Write unit tests for service layer methods
- Add integration tests for API endpoints
- Ensure proper test coverage for critical business logic

### Pull Request Guidelines
1. Create feature branches from the main branch
2. Write clear commit messages describing changes
3. Include tests for new functionality
4. Update documentation as needed
5. Ensure all tests pass before submitting