# Product Management System

An ASP.NET Core Razor Pages project demonstrating the Repository Design Pattern and product CRUD operations with ADO.NET and SQL Server LocalDB.

## Open and run in Visual Studio

1. Install **Visual Studio 2022** with the **ASP.NET and web development** workload and **SQL Server Express LocalDB**. The project targets **.NET 8**.
2. Open `Lab8_repo_design_SMT.sln` from this folder.
3. In Visual Studio, open `Lab8_repo_design_SMT/Database/SetupDatabase.sql` and execute it against `(localdb)\MSSQLLocalDB`. This creates the `BMS_DB` database and the `products` table, and inserts two sample products.
4. Set `Lab8_repo_design_SMT` as the startup project if needed, select the **https** or **http** launch profile, and press **F5** (or **Ctrl+F5**).

The app opens at `https://localhost:7007` or `http://localhost:5083`. If the browser warns about the local development certificate, trust the ASP.NET Core development certificate or use the **http** profile.

The connection string is in `Lab8_repo_design_SMT/appsettings.json`. The supplied setup script uses SQL Server LocalDB; if you use a different SQL Server instance, update that connection string to match it.

## Features

- Create, view, edit, and delete products.
- Store uploaded product images under `wwwroot/images/products`.
- Validate product fields and image uploads.
- Keep database access in `Data/ProductRepository.cs`.
