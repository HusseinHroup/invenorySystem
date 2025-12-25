# InOrder Inventory System (Back-end + Static Front-end)

This project serves a **Static HTML + JS** front-end from Spring Boot.

UI files are in:
- `src/main/resources/static/`

The UI calls your REST API endpoints under `/api/**` using **JWT Bearer token**.
The token is stored in the browser `localStorage`.

## Run the project

### 1) PostgreSQL

Make sure PostgreSQL is running and the following in:
- `src/main/resources/application.properties`
match your machine.

Current values in the project:
- `server.port=9090`
- `spring.datasource.url=jdbc:postgresql://localhost:5432/inventory_management?currentSchema=inventory&user=postgres&password=...`

### 2) Start Spring Boot

Use your IDE (Run the main Spring Boot application class) or Maven:

```bash
mvn clean spring-boot:run
```

### 3) Open the UI

After the app starts:
- `http://localhost:9090/` (auto-redirects by role)
- `http://localhost:9090/login.html`

## Default users

A `DataLoader` creates default roles and users on startup (login is by **email** + password):

- **Admin**: `admin@gmail.com` / `Admin123@`
- **Store manager**: `manager@gmail.com` / `Manager123@`
- **Customer**: `customer@gmail.com` / `Customer123@`

## UI sections

- Admin: `/admin/dashboard.html`
- Manager: `/manager/dashboard.html`
- Customer: `/customer/products.html`

## Notes

- I did **not** change your business logic.
- I only added missing `id` in product/customer DTO and user DTO to support the static UI tables and click actions.
- I added static-path access in `SecurityConfig` so HTML/CSS/JS load without authentication; API endpoints still require JWT.
