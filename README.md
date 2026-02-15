# SmartGated Platform

## Project Overview

SmartGated Platform is an automated secure gated platform designed for residential communities. It provides a comprehensive solution for managing community activities, incidents, notifications, posts, comments, reports, and user accounts. The platform enables residents, administrators, and security personnel to efficiently manage and monitor community affairs through a centralized system with robust authentication and authorization mechanisms.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              SmartGated Platform                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────┐    ┌──────────────────┐    ┌─────────────────────────┐ │
│  │   Presentation  │    │   Application    │    │      Domain Layer       │ │
│  │     Layer       │    │      Layer       │    │                         │ │
│  │                 │    │                  │    │  ┌─────────────────────┐ │ │
│  │  Controllers    │◄──►│  Services/       │◄──►│  │      Models         │ │ │
│  │  DTOs           │    │  Use Cases       │    │  │                     │ │ │
│  │  Security Config│    │                  │    │  │  - User             │ │ │
│  │                 │    │  - CategoryService│    │  │  - Post             │ │ │
│  │  - UserController│    │  - PostService   │    │  │  - Comment          │ │ │
│  │  - PostController│    │  - IncidentService│   │  │  - Incident         │ │ │
│  │  - IncidentCont. │    │  - NotificationSer│   │  │  - Report           │ │ │
│  │  - ...          │    │  - CommentService │    │  │  - Category         │ │ │
│  └─────────────────┘    │  - UserService    │    │  │  - Notification     │ │ │
│                         │  - ReportService  │    │  │                     │ │ │
│                         │                   │    │  └─────────────────────┘ │ │
│                         │  ┌───────────────┐│    │  ┌─────────────────────┐ │ │
│                         │  │   Repository  ││    │  │      Enums          │ │ │
│                         │  │     Layer     ││    │  │                     │ │ │
│                         │  │               ││    │  │  - UserRole         │ │ │
│                         │  │ - CategoryRepo││◄──►│  │  - IncidentStatus   │ │ │
│                         │  │ - PostRepo    ││    │  │  - GuestRequestStatus││ │
│                         │  │ - IncidentRepo││    │  │  - ReservationStatus│ │ │
│                         │  │ - UserRepo    ││    │  │  - FacilitiesStatus │ │ │
│                         │  │ - CommentRepo ││    │  │  - ...              │ │ │
│                         │  │ - Notification││    │  └─────────────────────┘ │ │
│                         │  │ - ReportRepo  ││    │                         │ │
│                         │  └───────────────┘│    │                         │ │
│                         └──────────────────┘    └─────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Key Workflows

### 1. User Authentication and Authorization Flow
```
User Request → OAuth2 Resource Server → JWT Token Validation → Security Context → Application Service → Response
```

### 2. Incident Reporting Workflow
```
1. Resident creates incident report
   ↓
2. IncidentController receives request and validates data
   ↓
3. IncidentService processes the incident creation
   ↓
4. Incident entity is persisted via IncidentRepository
   ↓
5. NotificationService creates notification for admins
   ↓
6. System sends notifications to relevant parties
```

### 3. Post Creation and Comment Flow
```
1. User creates a post
   ↓
2. PostController → PostService → PostRepository
   ↓
3. Post is saved to database
   ↓
4. Other users can comment on the post
   ↓
5. CommentController → CommentService → CommentRepository
   ↓
6. Comments are associated with the original post
```

### 4. Community Management Flow
```
1. Admin creates categories for organization
   ↓
2. Residents submit reports or incidents
   ↓
3. System routes notifications based on category and priority
   ↓
4. Moderators review and take action
   ↓
5. Status updates are tracked and communicated
```

## Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/smartgated/platform/
│   │       ├── PlatformApplication.java          # Main application class
│   │       ├── application/                      # Business logic layer
│   │       │   ├── service/                      # Service implementations
│   │       │   │   ├── category/                 # Category management services
│   │       │   │   ├── comment/                  # Comment management services
│   │       │   │   ├── incident/                 # Incident reporting services
│   │       │   │   ├── notification/             # Notification services
│   │       │   │   ├── post/                     # Post management services
│   │       │   │   ├── report/                   # Report management services
│   │       │   │   └── user/                     # User management services
│   │       │   └── usecase/                      # Use case definitions
│   │       │       ├── category/                 # Category use cases
│   │       │       ├── comment/                  # Comment use cases
│   │       │       ├── incident/                 # Incident use cases
│   │       │       ├── notification/             # Notification use cases
│   │       │       ├── post/                     # Post use cases
│   │       │       ├── report/                   # Report use cases
│   │       │       └── user/                     # User use cases
│   │       ├── domain/                           # Domain model layer
│   │       │   ├── enums/                        # Enum definitions
│   │       │   │   ├── facility/                 # Facility status enums
│   │       │   │   ├── guest/                    # Guest request status enums
│   │       │   │   ├── incident/                 # Incident status enums
│   │       │   │   ├── reservation/              # Reservation status enums
│   │       │   │   └── user/                     # User role enums
│   │       │   └── model/                        # Entity models
│   │       │       ├── category/                 # Category entity
│   │       │       ├── comments/                 # Comment entity
│   │       │       ├── incident/                 # Incident entity
│   │       │       ├── notification/             # Notification entity
│   │       │       ├── posts/                    # Post entity
│   │       │       ├── report/                   # Report entity
│   │       │       ├── reservation/              # Reservation entity
│   │       │       └── users/                    # User entity
│   │       ├── infrastructure/                   # Data access layer
│   │       │   └── repository/                   # JPA repositories
│   │       │       ├── category/                 # Category repository
│   │       │       ├── comment/                  # Comment repository
│   │       │       ├── incident/                 # Incident repository
│   │       │       ├── notification/             # Notification repository
│   │       │       ├── post/                     # Post repository
│   │       │       ├── report/                   # Report repository
│   │       │       └── user/                     # User repository
│   │       └── presentation/                     # Presentation layer
│   │           ├── config/                       # Configuration classes
│   │           │   └── SecurityConfig.java       # Security configuration
│   │           ├── controller/                   # REST controllers
│   │           │   ├── category/                 # Category controller
│   │           │   ├── comment/                  # Comment controller
│   │           │   ├── incident/                 # Incident controller
│   │           │   ├── notification/             # Notification controller
│   │           │   ├── post/                     # Post controller
│   │           │   ├── report/                   # Report controller
│   │           │   └── user/                     # User controller
│   │           └── dto/                          # Data Transfer Objects
│   │               ├── category/                 # Category DTOs
│   │               ├── comment/                  # Comment DTOs
│   │               ├── incident/                 # Incident DTOs
│   │               ├── notification/             # Notification DTOs
│   │               ├── post/                     # Post DTOs
│   │               ├── report/                   # Report DTOs
│   │               └── user/                     # User DTOs
│   └── resources/
│       ├── application.properties                # Application configuration
│       └── static/                               # Static assets
└── test/                                         # Test sources
    └── java/
        └── com/smartgated/platform/
```

## Installation & Setup

### Prerequisites
- Java 17 or higher
- Maven 3.6.0 or higher
- PostgreSQL (or H2 for development)

### Steps
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd smartgated-platform
   ```

2. Configure the database connection in `application.properties`:
   ```properties
   # For PostgreSQL
   spring.datasource.url=jdbc:postgresql://localhost:5432/smartgated_db
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   
   # For H2 (development)
   # spring.datasource.url=jdbc:h2:mem:testdb
   # spring.datasource.driverClassName=org.h2.Driver
   # spring.datasource.username=sa
   # spring.datasource.password=password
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

### Running the Application
The application starts on port 8080 by default. Access the API documentation at:
```
http://localhost:8080/swagger-ui.html
```

### API Endpoints
- `POST /api/v1/users` - Create a new user
- `GET /api/v1/posts` - Retrieve all posts
- `POST /api/v1/incidents` - Report a new incident
- `GET /api/v1/notifications` - Get user notifications
- `POST /api/v1/reports` - Submit a report
- `GET /api/v1/categories` - Get all categories

### Authentication
The platform uses OAuth2 with JWT tokens for authentication. To access protected endpoints:
1. Obtain a token from the authentication server
2. Include the token in the Authorization header: `Bearer <token>`

## Dependencies

### Core Dependencies
- **Spring Boot Starter Web**: Web application framework
- **Spring Boot Starter Data JPA**: Database persistence with JPA
- **Spring Boot Starter Security**: Security framework
- **Spring Boot Starter OAuth2 Resource Server**: OAuth2 authentication
- **Lombok**: Code generation for boilerplate code
- **H2 Database**: In-memory database for development
- **PostgreSQL Driver**: Production database driver
- **SpringDoc OpenAPI**: API documentation generator

### Testing Dependencies
- **Spring Boot Starter Data JPA Test**: JPA testing utilities
- **Spring Boot Starter Security Test**: Security testing utilities
- **Spring Boot Starter Validation Test**: Validation testing utilities

## Contributing

### Development Guidelines
1. Follow standard Java naming conventions
2. Use Lombok annotations to reduce boilerplate code
3. Write unit tests for all business logic
4. Document public methods and classes
5. Follow the existing architectural patterns (presentation, application, domain, infrastructure layers)

### Code Standards
- Use Spring Boot best practices
- Implement proper error handling
- Follow security best practices (input validation, SQL injection prevention)
- Maintain consistent logging throughout the application
- Use proper exception handling with custom exceptions where needed

### Pull Request Process
1. Create a feature branch from the main branch
2. Make your changes following the coding standards
3. Add tests for new functionality
4. Update documentation as necessary
5. Submit a pull request with a clear description of the changes
6. Wait for code review and address any feedback