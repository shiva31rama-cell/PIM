# Pharmacy Inventory Management — Project and Interview Guide

## 1. Explain it simply

PIM is a pharmacy inventory prototype. It helps an administrator or staff member record medicine batches, suppliers and stock movements, then review low-stock and expiry information. It is about inventory tracking—not medical advice, medicine prescribing, dispensing or regulatory billing.

A concise interview introduction:

> “I developed a pharmacy inventory prototype using Node.js, Express and MongoDB. The browser interface is built with HTML, CSS and JavaScript. The backend manages authentication, staff roles, medicine batch records, suppliers and stock movements. The dashboard derives low-stock and expiry alerts from the stored batch data. I also record stock movement history so changes can be traced.”

## 2. Technology stack

| Technology | Role |
| --- | --- |
| HTML, CSS, browser JavaScript | Frontend interface and API calls |
| Node.js | Backend runtime |
| Express | REST API and middleware |
| MongoDB Atlas | Persistent medicine, supplier, user and movement data |
| Mongoose | MongoDB models and database operations |
| bcryptjs | Password hashing |
| JSON Web Token | Authenticated API requests |
| Helmet | HTTP security headers |
| express-rate-limit | Request rate limiting |
| dotenv | Local environment configuration |
| Render | Hosting configuration |

The frontend and API are served by the same Node application, so the documented setup does not require a separate frontend origin.

## 3. Main workflow

1. On first use, an administrator creates the initial admin account. Public self-registration is intentionally disabled after setup.
2. The administrator adds suppliers.
3. The administrator creates medicine batch records, including batch number, expiry date, purchase/selling price, reorder level and location.
4. Staff record stock receipts or stock-out movements rather than silently changing balances.
5. The application updates the relevant batch quantity and stores a movement record containing actor/time/quantity/resulting balance.
6. Dashboard/report views derive inventory value, low-stock warnings and expiry-related lists from the entered records.
7. CSV exports help the business review inventory outside the application.

All displayed inventory figures depend on accurate, current information entered by authorised users.

## 4. Repository structure

- `server.js`: database connection and HTTP server startup.
- `app.js`: Express application/API logic and route handling.
- `public/index.html`: application shell.
- `public/styles.css`: responsive styling.
- `public/app.js`: browser UI and API interaction.
- `.env.example`: safe variable-name template.
- `render.yaml`: deployment configuration.
- `package.json`: dependencies and scripts.

The current backend places substantial application logic in a single `app.js` file. That is understandable for a compact prototype, but a future maintainability improvement would be separating route definitions, controllers, validation and service logic.

## 5. Run locally

Requirements: Node.js 20+ and access to a MongoDB database.

```bash
npm install
```

Copy `.env.example` to `.env`, then set a private MongoDB URI and a strong JWT secret. Start the application:

```bash
npm start
```

Open the local address described in the README (default port 10000). Never commit `.env`, database credentials or real pharmacy/customer records.

## 6. Verification

The repository's current `npm test` script runs `node --check` on the server and browser JavaScript files. This checks syntax; it is not a full behavioral test suite.

A stronger test plan should cover:
- First-admin setup only works once.
- Staff cannot access administrator-only account management.
- Unauthenticated requests are rejected.
- Invalid medicine, supplier and stock movement fields are rejected.
- Stock-out cannot create an invalid negative balance.
- Empty/invalid quantities and date edge cases are handled.
- Expired and soon-to-expire batches are classified correctly.
- CSV export matches the filtered records.
- Concurrent stock updates do not lose movements.

## 7. Interview questions

**Why store a medicine batch separately?**  
Different batches of the same medicine can have different expiry dates, purchase costs and quantities. Tracking batches individually makes expiry and stock handling more accurate.

**Why record stock movements?**  
A movement history provides an audit trail: who changed stock, when, by how much and what the resulting balance was.

**Why use MongoDB?**  
The application stores related records such as users, suppliers, batches and stock movements as documents. Mongoose supplies models and schema-level validation helpers.

**What is JWT used for?**  
The server signs a token after successful login, and protected API requests use it to prove the user's authenticated identity. The secret must remain private.

**How is low stock calculated?**  
The current application compares batch/medicine stock data against configured reorder levels. Explain the actual logic from `app.js` before describing any exact aggregation.

**What is the main architectural improvement you would make?**  
Split the large backend module into routes, controllers, services, models and validators, then add behavioral API tests and database integration tests.

## 8. Honest limitations

This is an educational inventory prototype, not a complete pharmacy operations/compliance product. It is not a dispensing, prescription, billing, tax or regulatory system. Inventory accuracy depends on correct data entry. Do not use it as the only operational record for a real pharmacy without independent security review, backups, tested recovery and appropriate domain compliance work.

Render free-tier behavior and Atlas plan constraints may change; verify the current hosting plan before a production handoff.
