# Security Notes — AutoLoc API

## 1. Security Configuration
- Added `spring-boot-starter-security` in `pom.xml`.
- Configured `SecurityConfig` (`fr.ece.autoloc.config`) with `InMemoryUserDetailsManager` and `BCryptPasswordEncoder`.
- Enabled HTTP Basic authentication (`httpBasic`).

## 2. Test Users & Roles
| Username | Password | Role |
|---|---|---|
| `student` | `student123` | `USER` |
| `admin` | `admin123` | `ADMIN` |

## 3. Endpoint Authorization Rules
- `/api/public/**` — `permitAll()` (accessible without authentication)
- `/api/admin/**` — `hasRole("ADMIN")` (admin only)
- `/api/**` — `hasAnyRole("USER", "ADMIN")` (authenticated users)
- Any other request — `authenticated()`

## 4. Verification Results (Postman on port 8081)
- **401 Unauthorized:** `GET http://localhost:8081/api/hello` with **No Auth** — rejected as unauthenticated.
- **200 OK:** `GET http://localhost:8081/api/hello` with **Basic Auth** (`student` / `student123`) — returned `Hello, authenticated user`.
- **403 Forbidden:** `GET http://localhost:8081/api/admin/report` with **Basic Auth** (`student` / `student123`) — blocked due to missing `ADMIN` role.