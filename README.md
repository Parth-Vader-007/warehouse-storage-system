# Web Warehouse Storage System

A web application for warehouse storage management, customer management, finance analytics, and lease tracking.

## Project structure

- `SRC/`
  - `client/` — frontend HTML, CSS, and JavaScript pages
  - `server/` — Express backend and database connectivity
- `DUMP/` — SQL dump file for recreating the database (`DUMP.sql`)

## Summary

The frontend is a navigation shell that loads four client pages inside an iframe:

- `customer.html` — manage customers
- `finance.html` — warehouse income and average pricing analytics
- `storage.html` — storage query tools for warehouses and rooms
- `lease.html` — lease expiry lookup

The backend exposes REST APIs to support these pages and uses MySQL for persistence.

## Technologies

- Node.js
- REST API
- Express.js
- MySQL / mysql2
- Vanilla HTML/CSS/JavaScript
- CORS

## Getting started

### Prerequisites

- Node.js installed
- MySQL server installed and running
- A MySQL database matching the dump schema

### Setup

1. Change into the server folder:

   ```bash
   cd SRC/server
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Configure the database connection in `SRC/server/db.js`.

   The current configuration is:

   ```js
   const pool = mysql.createPool({
       host: 'localhost',
       user: 'root',
       password: 'YourPasswordHere',
       database: 'sys',
   });
   ```

   Update `host`, `user`, `password`, and `database` to match your MySQL setup.

4. Load the database schema/data from `DUMP/DUMP.sql` into your MySQL instance.

   Example using the MySQL CLI:

   ```bash
   mysql -u root -p < ../DUMP/DUMP.sql
   ```

## Run the application

From `SRC/server`:

```bash
npm start
```

Then open:

```text
http://localhost:3000
```

## Frontend pages

### `index.html`

- Main navigation shell
- Loads client pages inside an iframe
- Uses `script.js` for page switching and history state

### `customer.html`

- Displays customer list and search
- Provides a form to create or edit customers
- Uses `customer.js`

### `finance.html`

- Select a warehouse and storage type
- Shows:
  - total income for a warehouse
  - average price per square foot for a storage type
  - combined income for warehouse + storage type
- Uses `finance.js`

### `storage.html`

Provides three storage-related queries:

1. Warehouses with available rooms for a selected storage type
2. Room search by warehouse, storage type, and price range
3. Available rooms by postal code, storage type, and minimum dimensions

Uses `storage.js`.

### `lease.html`

- Enter a number of days
- Returns leases ending within that interval
- Uses `lease.js`

## Backend routes

### Customer API

- `GET /api/customers` — list all customers
- `POST /api/customers` — create a customer
- `PUT /api/customers/:email` — update a customer by email
- `PUT /api/customers` — update with originalEmail in request body
- `DELETE /api/customers/:email` — delete customer and related leases/transactions

### Lease API

- `GET /api/lease?daysRemaining=<n>` — list leases ending within `n` days

### Storage API

- `GET /api/storage/warehouses-with-storage?storageType=<type>` — warehouses with available rooms of a type
- `GET /api/storage/rooms-by-price?warehouseID=<id>&storageType=<type>&priceRange=<range>` — rooms filtered by price range and type
- `GET /api/storage/available-rooms?postalCode=<code>&roomType=<type>&minLength=<n>&minWidth=<n>&minHeight=<n>` — available rooms matching size, type, and postal code

### Finance API

- `GET /api/income/warehouses` — list warehouse IDs
- `GET /api/income/total/:warehouseID` — total income for a warehouse
- `GET /api/income/totaltype/:warehouseID/:storageType` — income for a specific warehouse and storage type

### Average price API

- `GET /api/avg/storageTypes` — list distinct storage types
- `GET /api/avg/avgPrice/:storageType` — average rental price per square foot for a storage type

## Notes

- The server serves static client files from `SRC/client`
- The app is designed to run from `SRC/server` with the server listening on port `3000`
- Update the DB connection settings before running

## Troubleshooting

- If the frontend does not load, verify the server started successfully and `http://localhost:3000` is reachable
- If database queries fail, confirm MySQL has the expected schema and data from `DUMP/DUMP.sql`
- If customer actions fail, confirm the `Customer` table exists and the connection credentials are correct

