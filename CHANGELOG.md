# Online-Shop2 Changelog

Project: **Online-Shop2**  
Developer: **Logan Matambanadzo**  
Work date: **14 December 2026**  
Guide: *Linked tables and JOINs: a step-by-step guide for beginners* (Leila, 13 December 2026)

> This is a record of the work discussed and the steps in the supplied Session 1 guide. Items marked **verify** have not been checked against your local project. Do not claim a test passed until you have run it.

## Version history

| Version | Date | Change | Files | Status |
|---|---|---|---|---|
| v1.0 | Before 14 Dec | Existing Tutorial 09 shop with products CRUD and starter products | `server.js`, `routes/products.js`, `db.js` | Baseline described in guide; verify Git history |
| v1.1 | 14 Dec | Define linked customers, orders and order_items tables | `schema.sql` | Guide step; verify locally |
| v1.2 | 14 Dec | Load schema from file and enable foreign keys | `db.js` | Guide step; verify locally |
| v1.3 | 14 Dec | Seed customers, orders and items; inspect database | `db.js`, optional `look-inside.js` | Guide step; verify locally |
| v1.4 | 14 Dec | Test foreign-key and positive-quantity constraints | `check-session1.js`, test log | Test cases documented; execution not confirmed |
| v1.5 | 14 Dec | Move product SQL into model; update all five routes | `models/productModel.js`, `routes/products.js` | Route code reviewed in chat; verify local files |

**Important:** These are *suggested milestone labels*, not proof that these Git versions already exist. The guide explicitly suggests the v1.5 commit. Session 2 JOIN queries and responsive pages are **not documented as completed** in today's conversation.

## Detailed changes

### v1.1: Linked tables
- Added `customers` with `id`, `name`, and unique `email`.
- Added `orders` with `customer_id` foreign key to `customers.id` and default order date.
- Added `order_items` with foreign keys to `orders.id` and `products.id`, positive quantity check, and purchase-time price.
- Relationship: customer → orders → order_items → products.

### v1.2: Database setup
- `db.js` imports Node's `fs` module.
- Enables `db.pragma('foreign_keys = ON')`.
- Executes `schema.sql` using `db.exec(fs.readFileSync(path.join(__dirname, 'schema.sql'), 'utf8'))`.
- Uses `CREATE TABLE IF NOT EXISTS` to avoid rebuilding tables on every startup.

### v1.3: Starter data and inspection
- Planned seed data: Amira Khan, Ben Jones, Chloe Smith; two orders; three order items.
- Seed order: customers first, orders second, order items last.
- Optional `look-inside.js` inspects tables, foreign keys, items and order total.
- Expected order 1 total: `2 × 4.99 + 24.99 = 34.97`.
- **Caution:** The guide's `if (count('customers') === 0)` guards all three sets of inserts. If customers exist but orders are missing, the latter will not be reseeded. Verify actual data before resetting anything.

### v1.4: Constraint testing
- Test 7: inserting an order for nonexistent customer `99` should fail with `FOREIGN KEY constraint failed`.
- Test 8: inserting an order item with `quantity = 0` should fail with `CHECK constraint failed`.
- Rejected inserts should not be saved.
- Expected automated result: checks 7 and 8 pass in `node check-session1.js`.
- The separate `Online-Shop2-Test-Log.md` has fields for actual outcomes and evidence.

### v1.5: Product model refactor
- Added `models/productModel.js` with `findAll`, `findById`, `create`, `update`, `remove`.
- `routes/products.js` imports `Product` from `../models/productModel` instead of importing the database.
- `GET /api/products` calls `Product.findAll()`; optional category filter and price/name sorting stay in route.
- `GET /api/products/:id` calls `Product.findById(id)`.
- `POST /api/products` validates and calls `Product.create(req.body)`; returns 201.
- `PUT /api/products/:id` validates and calls `Product.update(id, req.body)`; returns 404 if absent.
- `DELETE /api/products/:id` calls `Product.remove(id)`; returns 404 if absent.
- Fixed a syntax error in GET by removing leftover `.prepare(...).get(id)` lines after `Product.findById(id)`.
- Goal: **no SQL statements in `routes/products.js`**. SQL remains in the model and database setup, where it belongs.

## Test checklist (fill in after running)

| Test | Command / action | Expected | Actual | Result |
|---|---|---|---|---|
| Syntax | `node --check routes/products.js` | No syntax error | Pending | Pending |
| Session 1 | `node check-session1.js` | 11/11 checks pass | Pending | Pending |
| List | `GET /api/products` | JSON array | Pending | Pending |
| Read | `GET /api/products/1` | Product JSON or 404 if absent | Pending | Pending |
| Create | `POST /api/products` valid JSON | 201 and created product | Pending | Pending |
| Update | `PUT /api/products/:id` valid JSON | 200 and updated product | Pending | Pending |
| Delete | `DELETE /api/products/:id` existing id | 200 and success message | Pending | Pending |
| Missing id | `GET /api/products/999999` | 404 if missing | Pending | Pending |
| Invalid id | `GET /api/products/abc` | 400 | Pending | Pending |
| Foreign key | Insert order with customer 99 | Rejected | Pending | Pending |
| Quantity | Insert item with quantity 0 | Rejected | Pending | Pending |

## Next work (not yet claimed complete)
- Session 2: JOIN queries, linked-data endpoints, responsive pages, and `node check-session2.js`.
- Consider transactions for placing orders and updating stock as an optional bonus.
- Record screenshots or terminal output in the test log.
