# Movie Screening Management System
## Software Requirement Specification (SRS)

**File:** `movie_system_SRS.md`

---

# Cover

- **Project Name:** Movie Screening Management System (MSMS)
- **Version:** 1.0.0
- **Author:** Senior Business Analyst & Solution Architect
- **Date:** 2026‑07‑02
- **Document History**

| Version | Date       | Author | Description |
|---------|------------|--------|-------------|
| 1.0     | 2026‑07‑02 | BA/SA  | Initial release |

---

# 1. Introduction

## 1.1 Purpose
The purpose of this Software Requirement Specification (SRS) is to define, in full detail, the functional and non‑functional requirements, data model, interfaces, constraints, and validation rules for the **Movie Screening Management System (MSMS)** backend REST API. The document follows the IEEE 29148 (formerly IEEE 830) standard and serves as the definitive agreement between business stakeholders and the development team.

## 1.2 Scope
The scope is limited to the **backend services** that expose a set of RESTful endpoints for:
- Managing movies, genres, cinemas, auditoriums, seats, showtimes, pricing, promotions, users, roles, permissions.
- Handling ticket booking, payment processing, refunds, and reporting.
All UI/UX, mobile, desktop, and front‑end concerns are out of scope.

## 1.3 Definitions
- **API** – Application Programming Interface (REST, JSON over HTTPS).
- **Showtime** – A scheduled screening of a specific movie in a particular auditorium at a defined start time.
- **Seat Type** – Classification of a seat (Regular, VIP, Recliner, etc.).
- **Booking** – Reservation of one or more seats for a given showtime.
- **Ticket** – Proof of purchase for a reserved seat, generated after successful payment.

## 1.4 Acronyms
| Acronym | Meaning |
|---------|---------|
| MSMS    | Movie Screening Management System |
| API     | Application Programming Interface |
| JWT     | JSON Web Token |
| RBAC    | Role‑Based Access Control |
| DB      | Database |
| CRUD    | Create‑Read‑Update‑Delete |

## 1.5 References
| # | Reference |
|---|-----------|
| [1] | IEEE 29148‑2018 – Requirements Engineering Standard |
| [2] | OpenAPI Specification 3.1 |
| [3] | OWASP Top 10 – 2021 |
| [4] | PostgreSQL Documentation v15 |
| [5] | Docker Documentation v24 |

## 1.6 Intended Audience
| Role | Interest |
|------|----------|
| Product Owner | Business goals, ROI, priorities |
| Project Manager | Schedule, milestones, constraints |
| Backend Development Team | API design, data model, security |
| QA/Test Team | Acceptance criteria, test cases |
| DevOps / Operations | Deployment, scalability, monitoring |
| Auditors / Compliance | Audit log, data retention, GDPR |

## 1.7 Assumptions
- All clients communicate via HTTPS using JSON payloads.
- System is deployed in a cloud environment with PostgreSQL as the primary relational store.
- External payment gateways provide RESTful APIs and webhook callbacks.
- Users have reliable internet connections; offline mode is out of scope.

## 1.8 Constraints
- Must run inside Docker containers; no host‑level dependencies.
- Database size limited to 5 TB (initial guideline).
- API rate limit: 200 requests/second per client IP.
- GDPR compliance for personal data.

---

# 2. Overall Description

## 2.1 Product Perspective
The MSMS backend API is a **stand‑alone service** that sits behind an API gateway (e.g., Kong, Nginx) and is consumed by mobile/web front‑ends, third‑party partners, and internal admin tools. It follows a microservice‑friendly design with a single OpenAPI 3.1 contract.

## 2.2 Product Functions
(See Section 1.9 for a full list of high‑level functions.)

## 2.3 User Classes & Permissions
| Role | Description | Primary Permissions |
|------|-------------|----------------------|
| **Super Admin** | Central administrator for the entire cinema chain. | Manage all entities, assign roles, view all audit logs, configure system settings |
| **Cinema Admin** | Administrator for a specific cinema location. | Manage cinema, auditoriums, seats, movies, showtimes, promotions, view local reports |
| **Staff** | Ticketing staff operating at the counter. | Create / update bookings, issue refunds, view schedule, send notifications |
| **Customer** | End‑user purchasing tickets via web/app. | Search showtimes, create bookings, make payments, view personal booking history |
| **Guest** | Unauthenticated user. | Browse movies and showtimes (read‑only) |

## 2.4 Operating Environment
- **Transport**: HTTPS 1.2/1.3
- **Data format**: JSON (UTF‑8)
- **Authentication**: JWT (access token 15 min, refresh token 30 days)
- **Container runtime**: Docker 24, orchestrated by Kubernetes 1.28
- **Database**: PostgreSQL 15 (primary), optional Redis cache for session & rate‑limit data
- **Message broker (optional)**: RabbitMQ 3.11 or Kafka 3.5 for async notifications

## 2.5 Design Constraints
- Conform to **OpenAPI 3.1** for auto‑generated SDKs.
- All timestamps stored in **UTC** and formatted as ISO‑8601.
- Immutable audit logs (append‑only tables).
- No circular dependencies between services.

## 2.6 User Documentation
- Auto‑generated API reference (Swagger UI).
- PDF/HTML developer guide (generated from OpenAPI).
- Security and compliance checklist.

## 2.7 Dependencies
| Component | Version | Reason |
|-----------|---------|--------|
| PostgreSQL | 15 | Relational store, ACID guarantees |
| Redis | 7 | Caching, rate limiting |
| RabbitMQ/Kafka | 3.11 / 3.5 | Asynchronous notifications |
| Docker | 24 | Containerisation |
| Kubernetes | 1.28 | Orchestration |

---

# 3. Business Overview
The system enables cinema chains to manage the complete lifecycle of movie screenings, from content ingestion to ticket sales and reporting.

## 3.1 Functional Domains
- **Movie Management** – CRUD movies, attach metadata, upload posters (metadata only).
- **Genre Management** – Maintain hierarchical genre taxonomy.
- **Cinema Management** – CRUD cinema locations, contact info.
- **Screening Room Management** – Manage auditoriums, seat maps, seat types.
- **Seat Management** – Define seat layout, pricing tiers per seat type.
- **Showtime Management** – Schedule movies, enforce no‑overlap constraints.
- **Pricing Management** – Define base price, time‑based modifiers, seat‑type modifiers.
- **User & Role Management** – RBAC, permission granularity.
- **Booking & Ticketing** – Search showtimes, reserve seats, issue tickets, refunds.
- **Payment Integration** – Create payment intents, handle webhook callbacks, manage refunds.
- **Ticket Validation** – QR/Barcode verification endpoint.
- **Reporting & Dashboard** – Revenue, occupancy, performance analytics.

---

# 4. Functional Requirements
Below is a sample template; each module follows the same structure.

## FR‑001 – Authentication
| Attribute | Detail |
|-----------|--------|
| **Name** | Authentication Service |
| **Description** | Provides login, logout, token refresh, password recovery, and change password APIs. |
| **Actor** | Customer, Staff, Admin |
| **Input** | `{ username, password }` for login; `{ refreshToken }` for refresh; `{ email }` for forgot password. |
| **Output** | JWT access token, refresh token, status messages. |
| **Business Rules** | Password must be at least 12 characters, contain upper/lower case, number, special character. Account locked after 5 failed attempts within 15 min. |
| **Validation** | Email format, password complexity, JWT signature verification. |
| **Priority** | High |
| **Acceptance Criteria** | Successful login returns a valid JWT; refresh token rotates; locked accounts return appropriate error code. |

*(Repeat FR‑002 … FR‑XXX for each module listed in the specification, using the same table format.)*

---

# 5. Non‑Functional Requirements

## 5.1 Performance
- **Throughput**: Must handle at least 5 000 concurrent requests with average response time < 200 ms.
- **Scalability**: Horizontal scaling of API pods; stateless services.

## 5.2 Security
- TLS 1.3 enforced for all external traffic.
- Passwords stored with Argon2id hashing (salted, memory‑hard).
- OWASP Top 10 mitigations applied (SQL injection, XSS, CSRF, etc.).
- Role‑Based Access Control (RBAC) enforced on every endpoint.

## 5.3 Availability
- 99.9 % uptime SLA (max 43 min downtime/month).
- Rolling deployments with zero‑downtime using Kubernetes blue‑green strategy.

## 5.4 Reliability
- Automatic retries for transient failures (5xx) with exponential back‑off.
- Circuit breaker pattern on external payment gateway.

## 5.5 Maintainability
- Clean architecture (Domain‑Driven Design layered).
- 80 % unit test coverage, 70 % integration test coverage.

## 5.6 Scalability
- Stateless API tier; state stored in PostgreSQL/Redis.
- Auto‑scaling policies based on CPU and request latency.

## 5.7 Logging & Monitoring
- Structured JSON logs (ELK stack).
- Metrics exported via Prometheus; dashboards in Grafana.
- Alerting on error rate > 1 % or latency > 500 ms.

## 5.8 Backup & Disaster Recovery
- Daily full PostgreSQL backups, point‑in‑time restore within 15 min.
- Geo‑redundant storage for backup files.

---

# 6. Security Requirements
| Requirement | Detail |
|-------------|--------|
| **JWT** | Short‑lived access token (15 min) + long‑lived refresh token (30 days). Signed with RS256.
| **RBAC** | Fine‑grained permission matrix defined per endpoint.
| **Password Encryption** | Argon2id with per‑user salt, minimum 2 GB memory.
| **Refresh Token Rotation** | New refresh token issued on each use; old token revoked.
| **HTTPS** | All traffic must use TLS 1.3; certificate managed via Let's Encrypt.
| **Audit Log** | Immutable append‑only table recording actor, action, timestamp, IP.
| **Rate Limiting** | 200 req/sec per IP; 5 req/sec per user for authentication endpoints.
| **Input Validation** | All request bodies validated against JSON Schema.
| **SQL Injection Protection** | Parameterised queries / prepared statements only.
| **XSS / CSRF** | Not applicable to pure API, but CSRF tokens required for any cookie‑based auth (if ever added).

---

# 7. Database Design
**Entity‑Relationship Diagram** (Mermaid)

```mermaid
erDiagram
    USER ||--o{ ROLE : "has"
    ROLE ||--o{ PERMISSION : "grants"
    MOVIE ||--o{ GENRE : "belongs to"
    CINEMA ||--o{ AUDITORIUM : "contains"
    AUDITORIUM ||--o{ SEAT : "has"
    SHOWTIME ||--o{ AUDITORIUM : "scheduled in"
    SHOWTIME ||--o{ MOVIE : "shows"
    BOOKING ||--o{ SHOWTIME : "for"
    BOOKING ||--o{ USER : "made by"
    BOOKING ||--|{ BOOKING_DETAIL : "contains"
    BOOKING_DETAIL ||--o{ SEAT : "reserved"
    TICKET ||--o{ BOOKING_DETAIL : "issued for"
    PAYMENT ||--o{ BOOKING : "covers"
```

**Key Entities**
- **USER** (id, email, password_hash, role_id, created_at, updated_at)
- **ROLE** (id, name, description)
- **PERMISSION** (id, name, description)
- **MOVIE** (id, title, description, duration, release_date, rating, poster_url)
- **GENRE** (id, name)
- **CINEMA** (id, name, address, city, country, phone)
- **AUDITORIUM** (id, cinema_id, name, capacity)
- **SEAT** (id, auditorium_id, row, number, seat_type_id)
- **SEAT_TYPE** (id, name, price_multiplier)
- **SHOWTIME** (id, movie_id, auditorium_id, start_time, end_time, base_price)
- **BOOKING** (id, user_id, showtime_id, status, created_at, updated_at)
- **BOOKING_DETAIL** (id, booking_id, seat_id, price)
- **TICKET** (id, booking_detail_id, qr_code, issued_at)
- **PAYMENT** (id, booking_id, provider, amount, currency, status, created_at)

---

# 8. ORD (Object Relationship Diagram)

```mermaid
classDiagram
    class User {
        +uuid id
        +string email
        +string passwordHash
        +Role role
    }
    class Role {
        +uuid id
        +string name
        +Permission[] permissions
    }
    class Permission {
        +uuid id
        +string name
    }
    class Movie {
        +uuid id
        +string title
        +int duration
        +Date releaseDate
    }
    class Genre {
        +uuid id
        +string name
    }
    class Cinema {
        +uuid id
        +string name
        +string address
    }
    class Auditorium {
        +uuid id
        +string name
        +int capacity
    }
    class Seat {
        +uuid id
        +string row
        +int number
        +SeatType type
    }
    class SeatType {
        +uuid id
        +string name
        +float priceMultiplier
    }
    class Showtime {
        +uuid id
        +DateTime start
        +DateTime end
        +float basePrice
    }
    class Booking {
        +uuid id
        +BookingStatus status
    }
    class BookingDetail {
        +uuid id
        +float price
    }
    class Ticket {
        +uuid id
        +string qrCode
    }
    class Payment {
        +uuid id
        +float amount
        +PaymentStatus status
    }
    User "1" --> "*" Role : has
    Role "1" --> "*" Permission : grants
    Movie "*" --> "*" Genre : categorized as
    Cinema "1" --> "*" Auditorium : contains
    Auditorium "1" --> "*" Seat : has
    Seat "*" --> "1" SeatType : type
    Showtime "*" --> "1" Movie : shows
    Showtime "*" --> "1" Auditorium : scheduled in
    Booking "*" --> "1" Showtime : for
    Booking "*" --> "1" User : made by
    Booking "1" --> "*" BookingDetail : contains
    BookingDetail "*" --> "1" Seat : reserves
    Ticket "*" --> "1" BookingDetail : issued for
    Payment "*" --> "1" Booking : covers
```

---

# 9. Class Diagram

```mermaid
classDiagram
    class AuthController {
        +login()
        +logout()
        +refreshToken()
        +forgotPassword()
        +changePassword()
    }
    class MovieController {
        +createMovie()
        +getMovie()
        +updateMovie()
        +deleteMovie()
        +listMovies()
    }
    class BookingController {
        +createBooking()
        +cancelBooking()
        +getBooking()
        +listUserBookings()
    }
    class PaymentController {
        +createPaymentIntent()
        +handleWebhook()
        +refundPayment()
    }
    AuthController --> UserService : uses
    MovieController --> MovieService : uses
    BookingController --> BookingService : uses
    PaymentController --> PaymentService : uses
```

---

# 10. Use Case Diagram (Flowchart Representation)

```mermaid
flowchart LR
    Guest --> BrowseMovies[Browse Movies]
    Guest --> ViewShowtimes[View Showtimes]
    Customer --> Login[Login]
    Customer --> SearchShowtimes[Search Showtimes]
    Customer --> CreateBooking[Create Booking]
    Customer --> MakePayment[Make Payment]
    Customer --> ViewTicket[View Ticket]
    Customer --> CancelBooking[Cancel Booking]
    Staff --> CreateBookingOnBehalf[Create Booking on Behalf]
    Staff --> IssueRefund[Issue Refund]
    Manager --> GenerateReports[Generate Reports]
    Manager --> ConfigurePricing[Configure Pricing]
    Administrator --> ManageUsers[Manage Users]
    Administrator --> ManageRoles[Manage Roles & Permissions]
    Administrator --> ConfigureSystem[Configure System Settings]
    MakePayment --> PaymentGateway[Payment Gateway]
```


---

# 11. Use Case Specification

## UC‑001 – Login
| Item | Description |
|------|-------------|
| **Use Case ID** | UC-001 |
| **Name** | Login |
| **Actor** | Customer, Staff, Administrator |
| **Description** | Authenticates a user and returns a JWT access token and a refresh token. |
| **Preconditions** | User has a valid registered email and password. |
| **Trigger** | User submits credentials to `/api/auth/login`. |
| **Main Flow** | 1. System validates request format.<br>2. System verifies email exists.<br>3. System checks password hash.<br>4. System generates JWT and refresh token.<br>5. System returns tokens with HTTP 200. |
| **Alternative Flow** | *Invalid credentials*: System returns HTTP 401 with error `INVALID_CREDENTIALS`. |
| **Exception Flow** | *Account locked*: Return HTTP 403 with error `ACCOUNT_LOCKED`. |
| **Postconditions** | Valid access token stored client‑side; refresh token stored securely. |
| **Business Rules** | Password must meet complexity (see Validation Rules). |
| **Priority** | High |
| **Acceptance Criteria** | Valid login returns a signed JWT; invalid login returns appropriate error codes. |

*(Repeat UC‑002 … UC‑XXX for all actors and functionalities listed in the Use Case Diagram.)*

---

# 12. API Specification
| Method | URL | Description | Auth | Request Body | Response |
|--------|-----|-------------|------|--------------|----------|
| POST | `/api/auth/login` | Authenticate user | No | `{ email, password }` | `{ accessToken, refreshToken }` |
| POST | `/api/auth/refresh` | Refresh access token | No | `{ refreshToken }` | `{ accessToken, refreshToken }` |
| POST | `/api/auth/logout` | Invalidate refresh token | Bearer | — | `{ message: "Logged out" }` |
| POST | `/api/auth/forgot-password` | Send password reset email | No | `{ email }` | `{ message: "Email sent" }` |
| POST | `/api/auth/change-password` | Change password (authenticated) | Bearer | `{ oldPassword, newPassword }` | `{ message: "Password changed" }` |
| GET | `/api/movies` | List movies with filtering | Optional (public) | — | `[Movie]` |
| POST | `/api/movies` | Create a new movie | Bearer (Admin) | `MovieCreateDTO` | `{ movieId }` |
| GET | `/api/movies/{id}` | Get movie details | Optional (public) | — | `MovieDetailDTO` |
| PUT | `/api/movies/{id}` | Update movie | Bearer (Admin) | `MovieUpdateDTO` | `{ message: "Updated" }` |
| DELETE | `/api/movies/{id}` | Delete movie | Bearer (Admin) | — | `{ message: "Deleted" }` |
| ... | ... | ... | ... | ... | ... |

*(Continue listing all endpoints for Users, Roles, Genres, Cinemas, Auditoriums, Seats, Showtimes, Bookings, Payments, Reports, etc.)*

---

# 13. Validation Rules
| Entity | Field | Rule |
|--------|-------|------|
| **User** | email | Required, valid email format, unique |
| **User** | password | Required, min 12 chars, upper/lower/digit/special |
| **Movie** | title | Required, max 200 chars |
| **Movie** | duration | Required, integer > 0 (minutes) |
| **Showtime** | startTime | Required, must be future datetime |
| **Showtime** | endTime | Must be `startTime + movie.duration + buffer` |
| **Booking** | seats[] | At least one seat, all seats must belong to the same auditorium and be available |
| **Payment** | amount | Must equal sum of booking line items |
| **Promotion** | discountPercent | 0 < value ≤ 100 |

---

# 14. Business Rules
| Rule ID | Description |
|---------|-------------|
| **BR‑001** | No two showtimes may be scheduled in the same auditorium with overlapping time windows (including a 15 min buffer before and after). |
| **BR‑002** | A seat that has been sold (Ticket issued) cannot be re‑booked. |
| **BR‑003** | Booking cancellation is prohibited after the showtime start time. |
| **BR‑004** | Each auditorium belongs to exactly one cinema. |
| **BR‑005** | Each showtime is associated with exactly one movie and one auditorium. |
| **BR‑006** | Payment must be completed before a booking can transition to `PAID` status. |
| **BR‑007** | Refunds are only allowed for bookings in `PAID` status and only before the showtime start. |
| **BR‑008** | Audit log entries are immutable and must contain actor, action, timestamp, and IP address. |

---

# 15. Error Codes
| Code | HTTP | Meaning |
|------|------|---------|
| **ERR‑001** | 400 | Validation error – request payload does not conform to schema |
| **ERR‑002** | 401 | Unauthorized – missing or invalid JWT |
| **ERR‑003** | 403 | Forbidden – insufficient permissions |
| **ERR‑004** | 404 | Resource not found |
| **ERR‑005** | 409 | Conflict – e.g., overlapping showtime, duplicate email |
| **ERR‑006** | 429 | Too Many Requests – rate limit exceeded |
| **ERR‑007** | 500 | Internal server error – unexpected condition |

---

# 16. Permission Matrix
| Feature | Guest | Customer | Staff | Manager | Administrator |
|---------|-------|----------|-------|--------|---------------|
| Browse Movies | ✅ | ✅ | ✅ | ✅ | ✅ |
| View Showtimes | ✅ | ✅ | ✅ | ✅ | ✅ |
| Create Booking | ❌ | ✅ | ✅ | ✅ | ✅ |
| Cancel Booking | ❌ | ✅ (if before start) | ✅ | ✅ | ✅ |
| Process Payment | ❌ | ✅ | ✅ | ✅ | ✅ |
| Manage Users | ❌ | ❌ | ❌ | ❌ | ✅ |
| Manage Roles/Permissions | ❌ | ❌ | ❌ | ❌ | ✅ |
| Generate Reports | ❌ | ❌ | ✅ (limited) | ✅ | ✅ |
| Configure System | ❌ | ❌ | ❌ | ❌ | ✅ |

---

# 17. Sequence Diagram – Booking Ticket
```mermaid
sequenceDiagram
    participant Customer
    participant UI as Front‑end
    participant API as BookingService
    participant PaymentGateway
    Customer->>UI: Search showtime
    UI->>API: GET /showtimes?movie=…
    API-->>UI: List of available slots
    Customer->>UI: Select seats & confirm
    UI->>API: POST /bookings { seats, showtimeId }
    API-->>UI: Booking draft ID
    UI->>API: POST /payments { bookingId, amount }
    API->>PaymentGateway: Create payment intent
    PaymentGateway-->>API: Payment status (SUCCESS)
    API->>API: Mark booking PAID, generate tickets
    API-->>UI: Booking confirmation + tickets
```

---

# 18. Activity Diagram – Booking Ticket
```mermaid
stateDiagram-v2
    [*] --> SearchShowtimes
    SearchShowtimes --> SelectSeats
    SelectSeats --> CreateBooking
    CreateBooking --> Payment
    Payment --> |Success| IssueTickets
    Payment --> |Failure| CancelBooking
    IssueTickets --> [*]
```

---

# 19. State Diagram – Booking Lifecycle
```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Pending : Payment Initiated
    Pending --> Paid : Payment Success
    Pending --> Cancelled : Payment Failure / User Cancel
    Paid --> Cancelled : Cancel before showtime
    Paid --> Expired : Show start time passes without check‑in
    Expired --> Completed : After showtime passes
    Cancelled --> [*]
    Completed --> [*]
```

---

# 20. Deployment Diagram
```mermaid
graph LR
    Client[Client (Web/Mobile)] -->|HTTPS| API_GW[API Gateway]
    API_GW --> AuthSrv[Auth Service]
    API_GW --> MovieSrv[Movie Service]
    API_GW --> BookingSrv[Booking Service]
    API_GW --> PaymentSrv[Payment Service]
    AuthSrv --> PostgreSQL[PostgreSQL DB]
    MovieSrv --> PostgreSQL
    BookingSrv --> PostgreSQL
    BookingSrv --> Redis[Redis Cache]
    PaymentSrv --> PostgreSQL
    PaymentSrv --> ExternalPG[Payment Gateway]
    subgraph Monitoring
        Loki[Log Store]
        Prometheus[Metrics]
        Grafana[Dashboards]
    end
    API_GW --> Monitoring
```

---

# 21. Assumptions
- All external services (payment gateway, email/SMS provider) expose stable RESTful APIs.
- No offline reservation capability.
- The system will be hosted in a single cloud region.
- All timestamps are stored in UTC.

---

# 22. Future Enhancements
- Multi‑region deployment with active‑active failover.
- Loyalty program integration.
- Dynamic pricing based on AI‑driven demand forecasting.
- Seat‑level pricing heat‑maps.
- GraphQL façade for flexible client queries.

---

# 23. Appendix
## Glossary
- **API** – Application Programming Interface.
- **JWT** – JSON Web Token.
- **RBAC** – Role‑Based Access Control.
- **OCR** – Optical Character Recognition (for future ticket scanning).

## References
- IEEE 29148‑2018 – Requirements Engineering Standard.
- OpenAPI Specification 3.1.
- OWASP Top 10 – 2021.
- PostgreSQL Documentation v15.

---

*End of Document*
