# 🚗 Vehicle Management API

This project is part of the **DIO Fullstack Bootcamp** and demonstrates a **.NET web API** for managing vehicles and administrators.  
The API uses **JWT authentication**, **role-based authorization**, and **Swagger** for interactive API documentation.

---

## Features

- **Authentication & Authorization**
  - Administrator login using JWT
  - Role-based access control (`Admin`, `Editor`)
- **Administrators**
  - Login endpoint returning JWT
  - Create, list, and retrieve administrators
- **Vehicles**
  - Create, list, retrieve, update, and delete vehicles
  - Input validation with clear error messages
- **Swagger UI**
  - Interactive API documentation with JWT support

---

## Technologies

- **Framework:** .NET 7 / ASP.NET Core  
- **Database:** MySQL via Entity Framework Core  
- **Dependency Injection:** Scoped services for `IAdministradorServico` and `IVeiculoServico`  
- **Authentication:** JWT Bearer tokens with symmetric key  
- **Endpoints** organized with tags `Administradores` and `Veiculos`  
