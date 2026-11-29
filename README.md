# Ahmed Ihab Zaky

### .NET Backend Developer

Computer Science graduate (Menoufia University, 2025) building secure,
well-structured REST APIs with ASP.NET Core. I focus on understanding
*why* an architectural choice is made, not just how to implement it.

📧 ahmeddehab454@gmail.com · 💼 [LinkedIn](https://www.linkedin.com/in/ahmed-ihab-b618ba265)

---

## Tech Stack

| Area | Tools |
|------|-------|
| **Language & Framework** | C#, ASP.NET Core Web API (.NET 8) |
| **Data** | Entity Framework Core, LINQ, SQL Server, MySQL (familiar) |
| **Architecture** | Clean Architecture, Layered Architecture, Repository Pattern, Service Layer, DTOs, Dependency Injection |
| **Security** | JWT Bearer Authentication, password hashing, ownership-based authorization |
| **Libraries** | AutoMapper, FluentValidation, MailKit |
| **Testing & CI** | xUnit, Moq, FluentAssertions, GitHub Actions |
| **Tools** | Git & GitHub, Visual Studio, Swagger/OpenAPI, Postman |

---

## Featured Projects

### 📋 [Job Application Tracker API](https://github.com/AhmedIhab454/JobTracker.Api)
Layered REST API for tracking job applications with status progression.

- Controllers → Services → Repositories separation, wired with Dependency Injection
- JWT authentication; every query is scoped to the authenticated user
- FluentValidation rules kept separate from DTOs
- Global exception-handling middleware with consistent error responses
- Unit tests with xUnit and Moq (services tested against mocked repositories)
- GitHub Actions pipeline builds and tests on every push

`ASP.NET Core` `EF Core` `SQL Server` `xUnit` `GitHub Actions`

### 📚 [Library Manager API](https://github.com/AhmedIhab454/LibraryManager) — *in progress*
Library system for books, authors, members and borrowing, built with Clean Architecture.

- Four projects (Core, Application, Infrastructure, Api) with enforced dependency direction
- Many-to-many relationships (books ↔ authors) and a borrow history that is never deleted (audit trail)
- Unique indexes on ISBN and email, eager loading to avoid N+1 queries
- AutoMapper profiles and business rules in the service layer

`ASP.NET Core` `EF Core` `AutoMapper` `Clean Architecture`

---

## More Projects

| Project | Description | Stack |
|---------|-------------|-------|
| [Task Manager API v2](https://github.com/AhmedIhab454/TaskManager.Api) | JWT auth, user-scoped tasks, DTOs, global error handling | ASP.NET Core, EF Core, SQL Server |
| [Expense Tracker API](https://github.com/AhmedIhab454/ExpenseTracker.Api) | REST API for tracking personal expenses | ASP.NET Core, EF Core |
| [Task Manager API v1](https://github.com/AhmedIhab454/TaskManger.Basic) | Basic CRUD API, where I started | ASP.NET Core, In-Memory DB |

---

## How I Work

- **Ownership checks on every endpoint** — users can only read or modify their own data
- **DTOs everywhere** — database entities are never exposed directly
- **Business rules live in services**, database access lives in repositories
- **Small, meaningful commits** with conventional messages (`feat:`, `fix:`, `docs:`, `test:`)
- **Secrets stay out of source control** — each repo ships an `appsettings.example.json`

---

## Currently Working On

- Finishing and deploying Library Manager to Azure
- SQL indexing and query performance in EF Core
- Role-based authorization and stronger password hashing (BCrypt)
