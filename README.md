# Master–Details Form (ASP.NET Core MVC)

An **ASP.NET Core 6 MVC** app that saves one master record together with many detail records in a single form, using **Entity Framework Core 6** and **SQL Server**.

- **Master – Applicant:** name, date, availability and a profile picture (file upload).
- **Details – Work experience:** company, designation and years of experience. An applicant can have several.
- Full CRUD: list, create, view details, edit and delete.

## Run it

1. Set your SQL Server connection string in `Employee/appsettings.json`.
2. Create the database from the included migration (Package Manager Console):
   ```
   Update-Database
   ```
3. Run the `Employee` project and open **Applicant**.

## Tech

C# · ASP.NET Core 6 MVC · Razor views · EF Core 6 · SQL Server
