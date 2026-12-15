# ECommerce Identity Session 05

A standalone copy of the catalog API with the Identity database and data seeding shown in the supplied Session 5 videos (Parts 04 and 05).

## What is included

- ASP.NET Core Identity with a custom `ApplicationUser` and an address entity.
- Separate catalog and Identity databases (`ECommerceIdentitySession05Store` and `ECommerceIdentitySession05Identity`).
- EF Core migrations for the catalog and Identity tables.
- Idempotent seeding for `Admin` and `SuperAdmin` roles and a local demo admin account.
- The existing product catalog API, catalog seed data, and images.

## Open and run

1. Open `ECommerceIdentitySession05.sln` in Visual Studio 2022.
2. Set `ECommerce.API` as the startup project.
3. Run the `https` profile. On first launch, the catalog migration and seed data are applied, then the Identity migration and roles/demo account are applied.
4. Open `/swagger` to view the API endpoints.

The default connection strings use `(localdb)\\MSSQLLocalDB`. Update `ConnectionStrings` in `ECommerce.API/appsettings.json` if your SQL Server instance is different.

The development-only demo account is `admin@local.test` / `Admin@12345` (username `demo.admin`). Change this sample password before using the project outside local development.

## Identity migration commands

The migration is already included, and startup applies it automatically. To use Visual Studio's Package Manager Console instead:

```powershell
Add-Migration CatalogInitialCreate -Context StoreDbContext -Project ECommerce.InfraStructure -StartupProject ECommerce.API -OutputDir Data\Migrations
Add-Migration IdentityInitialCreate -Context StoreIdentityDbContext -Project ECommerce.InfraStructure -StartupProject ECommerce.API -OutputDir Identity\Data\Migrations
Update-Database -Context StoreDbContext -Project ECommerce.InfraStructure -StartupProject ECommerce.API
Update-Database -Context StoreIdentityDbContext -Project ECommerce.InfraStructure -StartupProject ECommerce.API
```

These two videos cover Identity database setup and data seeding. Authentication endpoints and JWT are not part of the supplied video files.
