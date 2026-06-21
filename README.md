# 🛒 ECommerce API

A fully functional RESTful E-Commerce API built with **ASP.NET Core 8**, **Entity Framework Core**, **JWT Authentication**, and **BCrypt Password Hashing**.

## 🚀 Features

* ✅ JWT Authentication (Register & Login)
* ✅ Role-based Authorization (Admin & Customer)
* ✅ Automatic Admin User Seeding
* ✅ Products & Categories CRUD
* ✅ Order Management with Stock Control
* ✅ Swagger UI Documentation
* ✅ SQL Server Database with EF Core Migrations
* ✅ Secure Password Hashing with BCrypt

## 🛠️ Tech Stack

| Technology              | Purpose           |
| ----------------------- | ----------------- |
| ASP.NET Core 8          | Web Framework     |
| Entity Framework Core 8 | ORM & Database    |
| SQL Server              | Database          |
| JWT Bearer              | Authentication    |
| BCrypt                  | Password Hashing  |
| Swagger                 | API Documentation |

## 📁 Project Structure

```text
ECommerceAPI/
├── Controllers/      # API Endpoints
├── Models/           # Database Models
├── DTOs/             # Data Transfer Objects
├── Data/             # DbContext & Seed Data
└── Services/         # Business Logic
```

## 📦 Getting Started

### Prerequisites

* .NET 8 SDK
* SQL Server or LocalDB
* Visual Studio(optional)

### Installation

1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/ECommerceAPI.git
cd ECommerceAPI
```

2. Update connection string in `appsettings.json`

```json
"DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=ECommerceDB;Trusted_Connection=True;TrustServerCertificate=True"
```

3. Apply migrations

```bash
dotnet ef database update
```

4. Run the project

```bash
dotnet run
```

5. Open Swagger UI

```text
https://localhost:PORT/swagger
```

## 👑 Default Admin Account

The application automatically creates an Admin account when it starts for the first time.

| Field    | Value                                   |
| -------- | --------------------------------------- |
| Email    | [admin@shop.com](mailto:admin@shop.com) |
| Password | Admin123!                               |
| Role     | Admin                                   |

> The admin account is created only if no user with the admin email already exists.

## 🔐 API Endpoints

### Authentication

| Method | Endpoint             | Access |
| ------ | -------------------- | ------ |
| POST   | `/api/auth/register` | Public |
| POST   | `/api/auth/login`    | Public |

### Categories

| Method | Endpoint               | Access |
| ------ | ---------------------- | ------ |
| GET    | `/api/categories`      | Public |
| GET    | `/api/categories/{id}` | Public |
| POST   | `/api/categories`      | Admin  |
| PUT    | `/api/categories/{id}` | Admin  |
| DELETE | `/api/categories/{id}` | Admin  |

### Products

| Method | Endpoint                      | Access |
| ------ | ----------------------------- | ------ |
| GET    | `/api/products`               | Public |
| GET    | `/api/products/{id}`          | Public |
| GET    | `/api/products/category/{id}` | Public |
| POST   | `/api/products`               | Admin  |
| PUT    | `/api/products/{id}`          | Admin  |
| DELETE | `/api/products/{id}`          | Admin  |

### Orders

| Method | Endpoint                  | Access   |
| ------ | ------------------------- | -------- |
| GET    | `/api/orders`             | Customer |
| GET    | `/api/orders/{id}`        | Customer |
| POST   | `/api/orders`             | Customer |
| PUT    | `/api/orders/{id}/status` | Admin    |
| GET    | `/api/orders/all`         | Admin    |

## 🔑 Authentication

1. Login using an existing account or the seeded Admin account.
2. Copy the JWT token returned by the API.
3. Click **Authorize 🔒** in Swagger.
4. Enter:

```text
Bearer YOUR_TOKEN_HERE
```

5. Access protected endpoints according to your role.

## 🔒 Security

* Passwords are hashed using BCrypt before storage.
* JWT Bearer authentication protects secured endpoints.
* Role-based authorization restricts Admin-only operations.

## 📝 License

MIT License
