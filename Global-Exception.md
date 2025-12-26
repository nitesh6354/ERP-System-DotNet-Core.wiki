3️⃣ What is Global Exception Handling?
Simple Definition

A single centralized place that catches all exceptions thrown anywhere in the application.

4️⃣ What is Middleware (in simple words)?

Think of middleware as airport security ✈️

Request → Middleware → Controller → Service → Repository
                                     ↓
                                Exception occurs
                                     ↓
Request goes back through Middleware
👉 Middleware can:

Catch errors

Modify responses

Log issues

Stop crashes

5️⃣ What is Unified API Response?
Meaning

Every API must return the same response structure, whether success or failure.


6️⃣ Why ApiResponse<T> Exists
Purpose

ApiResponse<T> is a wrapper that:

Standardizes responses

Avoids random JSON outputs

Makes APIs predictable

One-liner to remember (Interview GOLD)

ApiResponse ensures consistent communication between backend and frontend.

7️⃣ How Exception Flow Works in Our Project
Controller
   ↓
Service
   ↓
Repository
   ↓
❌ Exception thrown
   ↓
ExceptionMiddleware catches it
   ↓
ApiResponse is created
   ↓
JSON returned to client

<html>
<body>
<!--StartFragment--><h2 data-start="2930" data-end="2971">8️⃣ Types of Errors We Handle Globally</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Error Type | Example
-- | --
Validation Error | FluentValidation failures
Business Rule Error | “Employee already exists”
Not Found | “Employee not found”
System Error | NullReference, SQL error

</div></div><!--EndFragment-->
</body>
</html>


9️⃣ Why This Makes You “Senior”

In interviews, when you say:

“We use centralized exception handling with middleware
and return unified API responses for consistency.”

👀 Interviewer immediately knows:

You worked on real systems

You understand clean architecture

You think like a product engineer


-----------------------------------------------------------------

DTO         → What data moves
Service     → What business does
Repository  → How data is stored
Middleware  → How errors are handled
ApiResponse → How API talks to client
