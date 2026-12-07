# MRKT Marketplace

A coursework marketplace with an ASP.NET Core API and a React frontend. Visitors can browse products, and signed-in users can manage their listings and try a browser-based cart.

![Marketplace product catalog with example listings](docs/images/marketplace.png)

## Features

- Browse the catalog and open individual product pages.
- Register and sign in using email and password. The API issues a JWT for authenticated requests.
- Create, edit, and delete your own listings.
- Add products to a local cart and adjust quantities. Checkout is a frontend simulation.

## Tech stack

ASP.NET Core 9, C#, Entity Framework Core, PostgreSQL, ASP.NET Core Identity, React, TypeScript, and Vite.

## Run locally

Install the .NET 9 SDK, PostgreSQL, Node.js 22.12 or newer, and OpenSSL. Create an empty PostgreSQL database for this app. From the repository root, configure the API using your own local database credentials.

```sh
cd BackendMarketplace
export ConnectionStrings__DefaultConnection='Host=localhost;Port=5432;Database=marketplace;Username=your_user;Password=your_password'
export Jwt__Key="$(openssl rand -hex 32)"
export Jwt__Issuer=marketplace
export Jwt__Audience=marketplace

dotnet tool install dotnet-ef --tool-path ./.tools --version 9.0.16
./.tools/dotnet-ef database update
dotnet run --no-launch-profile --urls http://localhost:5220
```

In another terminal, from the repository root:

```sh
cd frontend-marketplace
npm install
npm run dev -- --host localhost --port 5173 --strictPort
```

Open [http://localhost:5173/](http://localhost:5173/), register, and add a listing in **My listings**. See the [development guide](docs/DEVELOPMENT.md) for API routes and build commands.
