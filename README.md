# GiftsCorner Backend

REST API server for the **GiftsCorner** e-commerce application, powered by `json-server` and `db.json`.

## Run Locally
```bash
npm install
npm run dev
```
The API will be available at `http://localhost:3001` (endpoints: `/users`, `/categories`, `/products`, `/cart`, `/orders`, `/deliveries`, `/heroBanners`).

## Deploy on Render
- **Build Command:** `npm install`
- **Start Command:** `npm start`

## Frontend Repository
Connect this deployed backend URL to the **GiftsCornerFrontend** repository using the `VITE_API_URL` environment variable.
