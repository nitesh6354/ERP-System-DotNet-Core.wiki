Request
 → Exception Middleware
 → Authentication (JWT validation)
 → Authorization ([Authorize] check)
 → Controller
 → Response

-“JWT authentication is configured using middleware where tokens are validated against issuer, audience, expiry, and signing key before accessing protected APIs.”