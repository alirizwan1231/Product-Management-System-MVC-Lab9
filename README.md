# Product Management System (MVC) — SMT Lab 09

The Product Management System of Lab 08 rebuilt with the **MVC pattern**.
Products with photos are managed through Controllers, Models and Views.
This project is Lab 09 of the Software Modeling Technologies (Lab) course.

**Prepared by:** Ali Rizwan (25-ST-020)
**Class:** BS Software Engineering Technology, Semester 3 (B), PTUT Lahore
**Submitted to:** Sir Umar Hayat

## Features

- Product list with photo thumbnails and search by title
- Add a product with photo upload (only .jpg/.jpeg/.png/.webp, max 2 MB)
- Product details page
- Edit a product; a new photo can replace the old one (the old file is deleted)
- Delete a product together with its photo
- All SQL is inside one **Repository** class (`Data/ProductRepository.cs`)

## Technology

- ASP.NET Core MVC (.NET 10)
- Repository pattern + ADO.NET (Microsoft.Data.SqlClient), async methods
- SQL Server LocalDB — the same `ProductManagementDB` database as Lab 08
- Bootstrap 5

## Database setup

Run `database.sql` in SQL Server Management Studio (or Visual Studio SQL
Server Object Explorer). If the database was already created in Lab 08, this
step is not needed again — both applications use the same `dbo.products` table.

## How to run

1. Open `ProductManagementSystemMVC/ProductManagementSystemMVC.csproj` in Visual Studio 2022 or later.
2. Press **F5** (or run `dotnet run` inside the project folder).
3. Open the **Products** page from the top menu.
