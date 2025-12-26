Welcome to the ERP-System-DotNet-Core wiki!
1) DTOs (Clean API Contracts)
What is a DTO?

DTO = Data Transfer Object
Meaning: a simple class used only to send/receive data between API and client (frontend / Postman).

Why we use DTOs?

Because we should not expose our database entity directly.

Entity (Database Model) is for DB structure
DTO is for API communication

ERP Example

Your Employee entity may have fields like:

Id, Salary, IsDeleted, CreatedAt, UpdatedAt

But when creating employee from UI, you only want:

EmployeeCode, FirstName, LastName, Email, Phone, DateOfJoining, Salary

So you create:

CreateEmployeeDto (input)

EmployeeDto (output)

Benefits (industry reasons)

✅ Security: don’t expose sensitive fields (IsDeleted, audit fields, etc.)

✅ Control: API returns only what client needs

✅ Flexibility: you can change DB fields without breaking API

Interview line

“We use DTOs to separate API contracts from domain entities, prevent over-posting, and keep responses clean and secure.”

2) Service Interfaces
What is an Interface here?

An interface is a contract — it says:

“These methods must exist, but I won’t tell you how they work.”

Example:

public interface IEmployeeService
{
    Task<int> CreateAsync(CreateEmployeeDto dto);
    Task<IEnumerable<EmployeeDto>> GetAllAsync();
}

Why we use Service Interfaces?

✅ Loose coupling (API does not depend on exact class)

✅ Easy unit testing (you can mock interface)

✅ You can change implementation later without changing controller

Interview line

“Interfaces decouple controllers from business logic, improve testability, and support clean architecture.”

3) Service Implementations
What is service implementation?

It is the real class that writes the actual logic.

Interface says: “Create employee”
Service implementation does: “Validate → map DTO → save to DB → return Id”

Example:

public class EmployeeService : IEmployeeService
{
    public Task<int> CreateAsync(CreateEmployeeDto dto)
    {
        // business rules + save
    }
}

What should live in Services?

✅ Business logic:

validations (email unique)

business rules (salary > 0)

mapping DTO ↔ Entity

calling repositories/db context

❌ What should NOT live in services?

HTTP details (Ok(), BadRequest()) → that is controller job

Interview line

“Service implementations contain use-cases and business rules; controllers remain thin.”

4) Dependency Injection Setup
What is Dependency Injection (DI)?

DI means:

Instead of creating objects manually using new, we ask the framework to provide them.

Without DI (bad):

var service = new EmployeeService();


With DI (good):

public EmployeesController(IEmployeeService service)
{
    _service = service;
}


ASP.NET Core automatically gives the correct service object.

Why DI is used in industry?

✅ Loose coupling

✅ Easy testing

✅ Central place to manage dependencies

✅ Proper object lifetime management (Scoped/Transient/Singleton)

Where we setup DI?

In Program.cs:

builder.Services.AddScoped<IEmployeeService, EmployeeService>();


Meaning:

For each HTTP request, create one EmployeeService instance.

Interview line

“We use DI to follow IoC, keep components loosely coupled, and make the system testable and maintainable.”

How these 4 things connect (ERP flow)

Client/UI → API Controller → Service Interface → Service Implementation → DbContext/Repository → DB

DTOs = data format for client

Interface = contract used by controller

Implementation = logic

DI = how controller receives service

One-liner to remember (simple)

DTO: “What data API accepts/returns”

Interface: “What actions system provides”

Implementation: “How those actions are done”

DI: “How objects are provided automatically”