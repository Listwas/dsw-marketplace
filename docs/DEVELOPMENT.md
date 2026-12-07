# Developing MRKT Marketplace

| Directory | Contents |
| --- | --- |
| `BackendMarketplace/` | ASP.NET Core controllers, Identity, EF Core models, and migrations |
| `frontend-marketplace/` | React routes, API client, authentication, and browser cart |

The API listens on port 5220 in the README setup. Vite uses `http://localhost:5173`, which is the frontend origin allowed by the API's CORS configuration. The frontend client defaults to `http://localhost:5220/api`; set `VITE_API_URL` if the API URL changes.

`/api/products` exposes the catalog and authenticated listing changes. `/api/users` has registration, login, and profile endpoints. Listing edits and deletion check ownership. Cart data lives in browser storage, and the checkout confirmation does not create an order on the server.

Run `dotnet build` in `BackendMarketplace/` and `npm run build` in `frontend-marketplace/`. Set `ConnectionStrings__DefaultConnection` and `Jwt__Key` in the API process environment as shown in the [README](../README.md). Use a signing key of at least 32 bytes. Keep local database credentials, signing keys, and installed tools out of Git. The EF tool installation in the README is a one-time step per checkout.
