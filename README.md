# OmniCart — Smart Retail Inventory & Billing Management System

> **Java Full Stack Development — Industry Practice Project**
>
> A centralized retail management system integrating inventory management, point-of-sale billing, automated stock updates, sales analytics, revenue visualization and an intelligent business assistant.

**Live Application:** https://omnicart-phi.vercel.app/

**Project Status:** Successfully Developed, Tested & Deployed.

### Demo Login Credentials

| Account | Email ID | Password |
|---|---|---|
| **Admin** | `admin@omnicart.local` | `Admin@123` |
| **Cashier** | `staff@omnicart.local` | `Staff@123` |

Demo accounts are provided for academic evaluation and application testing.

---

## 1. Project Overview & Problem Statement

Small and medium-sized retail businesses frequently rely on manual processes to manage inventory, generate bills and maintain sales records. Traditional retail management practices suffer from:

1. **Manual Inventory Management:** Maintaining stock records manually increases the possibility of inaccurate inventory counts and operational errors.
2. **Inefficient Billing Processes:** Traditional billing methods consume time and increase the risk of calculation errors.
3. **Lack of Real-Time Stock Monitoring:** Retailers struggle to identify low-stock products and maintain adequate inventory levels.
4. **Limited Business Insights:** Manual sales records make it difficult to analyze revenue, sales trends and overall business performance.
5. **Fragmented Business Operations:** Separate tools for billing, inventory and reporting create unnecessary operational complexity.

**OmniCart** solves these challenges through:

- **Centralized Inventory Management:** Manage products, categories, pricing and stock through a unified platform.
- **Automated POS Billing:** Generate invoices with server-side price calculations and automatic inventory deductions.
- **Real-Time Inventory Tracking:** Monitor product availability and identify low-stock items.
- **Sales Analytics & Revenue Visualization:** Analyze historical transactions, revenue trends and business performance.
- **Intelligent Business Assistant:** Retrieve relevant business information through natural-language queries.
- **Secure Authentication:** Protect business operations through Spring Security and JWT-based authentication.

OmniCart is designed exclusively for internal retail operations. It is not an e-commerce platform and does not provide online shopping, customer accounts, online ordering or product delivery.

---

## 2. Project Objectives

- Digitize and simplify daily retail store operations.
- Automate inventory management and stock monitoring.
- Provide an efficient point-of-sale billing system.
- Reduce manual errors in billing and inventory calculations.
- Maintain centralized sales and transaction records.
- Provide actionable business insights through analytics.
- Implement secure authentication and authorization.
- Demonstrate practical Java Full Stack development and cloud deployment.

---

## 3. Technology Stack

OmniCart is developed using a modern **Java Full Stack architecture**, combining a React.js frontend with a Spring Boot backend and a relational MySQL database.

### 3.1 Frontend Technologies

| Technology | Purpose |
|---|---|
| **React.js 18** | Component-based user interface development |
| **Vite 8** | Frontend development and production build |
| **JavaScript** | Client-side application logic |
| **HTML5 & CSS3** | Application structure and styling |
| **React Router DOM** | Client-side navigation |
| **Axios** | REST API communication |
| **Lucide React** | Application icons |

### 3.2 Backend Technologies

| Technology | Purpose |
|---|---|
| **Java 17** | Core backend programming language |
| **Spring Boot 3.2.5** | Backend application framework |
| **Spring Security** | Authentication and authorization |
| **JWT** | Stateless token-based authentication |
| **Spring Data JPA** | Database persistence |
| **Hibernate** | Object-relational mapping |
| **Maven** | Dependency and build management |
| **Lombok** | Reduction of repetitive Java code |
| **RESTful APIs** | Frontend and backend communication |

### 3.3 Database & Cloud Infrastructure

| Technology | Purpose |
|---|---|
| **MySQL 8.4** | Relational database management |
| **Aiven** | Cloud-hosted MySQL database |
| **Docker** | Backend application containerization |
| **Render** | Java backend deployment |
| **Vercel** | React frontend deployment |
| **Git & GitHub** | Source code and version control |

---

## 4. Core Features & Functional Modules

### 4.1 Product & Category Management

- Create, update and manage product records.
- Organize products into categories.
- Maintain product pricing and stock information.
- Search and filter available products.

### 4.2 Inventory Management

- Monitor available product quantities.
- Identify low-stock products.
- Perform inventory adjustments.
- Automatically update stock after successful billing transactions.
- Prevent overselling through server-side stock validation.

### 4.3 Point-of-Sale (POS) Billing

- Search and select products for billing.
- Calculate transaction totals automatically.
- Validate product prices and available stock.
- Generate customer invoices.
- Print invoices for completed transactions.
- Deduct inventory quantities automatically.

### 4.4 Sales & Transaction Management

- Maintain historical sales records.
- Search and review previous transactions.
- Retrieve individual invoice details.
- Track daily sales and revenue.
- Preserve historical product prices within invoices.

### 4.5 Sales Analytics & Revenue Visualization

- Monitor overall business performance.
- Analyze historical sales transactions.
- Visualize revenue trends through interactive charts.
- Review sales and revenue statistics.
- Support data-driven retail management decisions.

### 4.6 Intelligent Business Assistant

OmniCart integrates an intent-based chatbot that enables users to retrieve relevant business information through natural-language queries.

Example queries include:

- Show today's sales.
- What is today's total revenue?
- Show low-stock products.
- How many products are available?
- Show recent transactions.

### 4.7 Employee Management

- Maintain cashier account information.
- Associate billing transactions with employee accounts.
- Track individual cashier transactions.
- Protect employee-related information through authentication and authorization.

---

## 5. System Architecture

OmniCart follows a layered client-server architecture that separates the presentation, business logic, security and database persistence layers.

```mermaid
flowchart TD
    A[React.js Frontend] --> B[Axios / REST APIs]
    B --> C[Spring Boot Backend]
    C --> D[Spring Security / JWT]
    D --> E[Controller Layer]
    E --> F[Service Layer]
    F --> G[Repository Layer]
    G --> H[JPA / Hibernate]
    H --> I[(MySQL Database)]
```

### Architecture Components

- **Presentation Layer:** React.js provides the application interface and manages user interactions.
- **Controller Layer:** Spring REST controllers receive HTTP requests and return structured responses.
- **Service Layer:** Implements billing, inventory, analytics and other business logic.
- **Repository Layer:** Manages database operations using Spring Data JPA.
- **Persistence Layer:** Hibernate maps Java entities to relational MySQL tables.
- **Security Layer:** Spring Security and JWT protect application resources.

---

## 6. Application Workflow

The complete retail transaction lifecycle is managed through an integrated workflow.

```mermaid
flowchart TD
    A[Product and Inventory Management]
    A --> B[Product Selection]
    B --> C[Stock and Price Validation]
    C --> D[Invoice Generation]
    D --> E[Automatic Inventory Deduction]
    E --> F[Sales Record Storage]
    F --> G[Revenue and Sales Analytics]
```

1. Products and inventory quantities are maintained within the system.
2. Products are selected during the billing process.
3. The backend validates stock availability and product prices.
4. A customer invoice is generated.
5. Inventory quantities are automatically deducted.
6. Transaction records are stored in the MySQL database.
7. Sales analytics and dashboard statistics are updated.

---

## 7. Database Design

OmniCart uses a relational MySQL database to maintain structured and consistent business information.

| Database Table | Description |
|---|---|
| **users** | Stores authenticated employee accounts |
| **categories** | Maintains product categories |
| **products** | Stores product details, pricing and stock |
| **sales** | Maintains completed sales transactions |
| **sale_items** | Stores individual products associated with sales |

### Entity Relationships

```mermaid
erDiagram
    CATEGORY ||--o{ PRODUCT : contains
    USER ||--o{ SALE : processes
    SALE ||--o{ SALE_ITEM : includes
    PRODUCT ||--o{ SALE_ITEM : references
```

**Data Integrity:** Financial calculations use Java's BigDecimal for decimal precision. Historical invoice records preserve product names and unit prices to maintain transaction accuracy.

---

## 8. Security & Data Integrity

OmniCart implements multiple security mechanisms to protect application resources and maintain transaction consistency.

- **JWT Authentication:** Stateless authentication using signed JSON Web Tokens.
- **Spring Security:** Protects application endpoints through authentication and authorization.
- **BCrypt Password Hashing:** Stores passwords securely in hashed form.
- **CORS Configuration:** Restricts cross-origin requests to configured frontend origins.
- **Environment Variables:** Keeps database credentials and JWT secrets outside the application source code.
- **Input Validation:** Validates incoming API requests on the server.
- **Transactional Billing:** Maintains consistency between sales records and inventory updates.
- **Atomic Stock Updates:** Prevents inventory overselling during billing operations.
- **Exception Handling:** Provides centralized and structured error responses.
- **TLS Encryption:** Protects communication with the cloud-hosted database.

---

## 9. Testing & Quality Assurance

The application has undergone backend unit testing, frontend build verification, database migration and cloud deployment validation.

| Testing Component | Result |
|---|---|
| **Backend Unit Tests** | 26/26 Passed |
| **Backend Compilation** | Successful |
| **Frontend Production Build** | Successful |
| **Last npm Security Audit** | 0 Vulnerabilities |
| **Database Migration** | Successful |
| **CORS Verification** | Successful |
| **Cloud Deployment** | Successful |

### Backend Unit Test Summary

| Test Module | Tests Passed |
|---|---:|
| Intent Detection | 8 |
| Assistant Service | 7 |
| Billing Service | 4 |
| Analytics Service | 7 |
| **Total** | **26** |

```text
Tests run: 26
Failures: 0
Errors: 0
Skipped: 0

BUILD SUCCESS
```

---

## 10. Cloud Deployment Architecture

OmniCart is deployed using a distributed cloud infrastructure that separates frontend hosting, backend services and database management.

```mermaid
flowchart TD
    A[GitHub Repository] --> B[Vercel]
    A --> C[Render]
    B --> D[React Frontend]
    C --> E[Docker / Spring Boot Backend]
    D -->|HTTPS REST API| E
    E --> F[(Aiven MySQL Database)]
```

| Component | Deployment Platform | Status |
|---|---|---|
| **React Frontend** | Vercel | Live |
| **Java Backend** | Render | Live |
| **MySQL Database** | Aiven | Running |
| **Containerization** | Docker | Completed |
| **Version Control** | GitHub | Completed |

**Frontend:** https://omnicart-phi.vercel.app/

**Backend:** https://omnicart-3ds1.onrender.com

The backend API requires authentication for protected resources.

---

## 11. Application Scope

OmniCart is suitable for internal retail management operations in:

- Retail stores
- Grocery shops
- Supermarkets
- Departmental stores
- Small and medium-sized retail businesses

The application focuses on inventory management, in-store billing, employee operations and business analytics rather than online retail transactions.

---

## 12. Academic Learning Outcomes

The development of OmniCart demonstrates practical implementation of:

- Java Full Stack Development
- Object-Oriented Programming
- Spring Boot Application Development
- RESTful API Design and Development
- React.js Frontend Development
- Relational Database Management
- Authentication and Authorization
- Layered Software Architecture
- Object-Relational Mapping
- Transaction Management
- Unit Testing and Quality Assurance
- Docker Containerization
- Cloud Computing and Deployment
- Git-Based Version Control

---

## 13. Future Enhancements

- GST and advanced tax calculations.
- Discount and coupon management.
- Barcode scanning integration.
- PDF invoice generation.
- Refund and return management.
- Supplier management.
- Multi-store inventory management.
- Advanced inventory forecasting.
- Automated business reports.
- Expanded automated frontend and end-to-end testing.

---

## 14. Deployment Notes & Limitations

- Free-tier backend hosting may experience cold-start delays after inactivity.
- Cloud database availability depends on the selected hosting plan.
- Demo accounts are intended for academic evaluation and testing.
- Confidential customer or business information should not be entered into the public demonstration.
- Further security reviews and end-to-end testing are recommended before commercial use.

---

## 15. Project Information

| Field | Details |
|---|---|
| **Project Name** | OmniCart |
| **Project Type** | Java Full Stack Project |
| **Academic Category** | Industry Practice Project |
| **Domain** | Retail Management |
| **Application Category** | Inventory & POS Billing System |
| **Architecture** | Client-Server / Layered Architecture |
| **Programming Languages** | Java & JavaScript |
| **Frontend Framework** | React.js |
| **Backend Framework** | Spring Boot |
| **Database** | MySQL |
| **Deployment Status** | Live |

---

**OmniCart — Manage Your Store. Simplify Every Sale.**

Developed using Java, Spring Boot, React.js and MySQL.

**Live Application:** https://omnicart-phi.vercel.app/
