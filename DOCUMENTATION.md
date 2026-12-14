# Online-Shop2: Development Documentation and Git Version Guide

**Developer:** Logan Matambanadzo  
**Date:** 14 December 2026  
**Scope:** Session 1 linked tables, constraints, and product model refactor. Session 2 is future work unless you have separately completed it.

## 1. Project overview

Online-Shop2 is a Node.js and Express shop application using SQLite through `better-sqlite3`. The browser or tester sends requests to the server; the product routes validate input and call a product model; the model runs SQL through `db.js` against `shop.db`.

**Request path:** Browser / tester → `server.js` → `routes/products.js` → `models/productModel.js` → `db.js` → `shop.db`.

## 2. File responsibilities

| File | Purpose |
|---|---|
| `server.js` | Starts Express, enables JSON body parsing, mounts API routes |
| `routes/products.js` | Handles HTTP requests, validation, status codes, filtering and sorting; **no SQL** |
| `models/productModel.js` | All SQL for product CRUD |
| `db.js` | Opens SQLite, enables foreign keys, loads schema and seed data |
| `schema.sql` | Defines the four tables and constraints |
| `validation.js` | Exports `validateProduct` |
| `shop.db` | Local database, usually not committed |
| `check-session1.js` | Automated Session 1 checks |
| `look-inside.js` | Optional inspection helper |
| `Online-Shop2-Test-Log.md` | Evidence and actual test outcomes |
| `Online-Shop2-CHANGELOG.md` | Version-by-version changes |

## 3. Database design

- `products`: existing shop products.
- `customers`: `id` primary key, required `name`, required unique `email`.
- `orders`: `id`, `customer_id` referencing `customers.id`, `order_date`.
- `order_items`: `id`, `order_id` referencing `orders.id`, `product_id` referencing `products.id`, `quantity > 0`, `price`.

One customer can have many orders. One order can contain many order items. A product can appear in many order items. Keeping price on each order item preserves historical purchase price.

### Why constraints matter

`FOREIGN KEY` prevents references to nonexistent parent rows. `CHECK (quantity > 0)` prevents zero or negative item quantities. `UNIQUE` prevents duplicate customer emails. Ensure `PRAGMA foreign_keys = ON` is active for every SQLite connection that writes data.

## 4. Product API

| Method | Path | Behaviour | Successful response |
|---|---|---|---|
| GET | `/api/products` | List products; `?category=` and `?sort=price` or `?sort=name` | 200 JSON array |
| GET | `/api/products/:id` | Find product by id | 200 JSON object |
| POST | `/api/products` | Validate and create product | 201 JSON object |
| PUT | `/api/products/:id` | Validate and replace product fields | 200 JSON object |
| DELETE | `/api/products/:id` | Remove product | 200 JSON message and id |

Invalid non-integer IDs return 400. Missing products return 404. Invalid product bodies return 400. `parseId` as supplied accepts any integer including zero and negatives, which then normally produce 404; tighten this only if your specification requires positive IDs.

Example request body for POST/PUT (subject to `validateProduct` rules):

```json
{"name":"Gaming Mouse","price":24.99,"category":"Electronics","stock":10}
```

## 5. Model methods

- `Product.findAll()` returns an array.
- `Product.findById(id)` returns a product or `undefined`.
- `Product.create(body)` inserts a product, then reads it back by new id.
- `Product.update(id, body)` updates fields, then returns the row or `undefined` if no row changed.
- `Product.remove(id)` returns `true` if a row was deleted, otherwise `false`.

Routes should not call `db.prepare` directly. SQL placeholders (`?`) in the model protect values from SQL injection.

## 6. Run and test

In the VS Code terminal, from the folder containing `server.js`:

```bash
npm install
node --check routes/products.js
npm start
```

In a second terminal:

```bash
node check-session1.js
```

Open `http://localhost:3000/api/products`. Use your existing `tester.html` or an API client to test POST, PUT, DELETE. Stop and restart the server after `.js` or `.sql` changes if you are not using an automatic watcher.

### Negative tests

Run separately:

```bash
node -e "require('./db').prepare('INSERT INTO orders (customer_id) VALUES (99)').run()"
node -e "require('./db').prepare('INSERT INTO order_items (order_id, product_id, quantity, price) VALUES (1, 1, 0, 24.99)').run()"
```

The first should fail a foreign-key constraint (assuming customer 99 does not exist); the second should fail a CHECK constraint (assuming order 1 and product 1 exist). These errors are **expected**. Record the actual output, date and result in the test log.

## 7. Git: make commits and versions safely

### First check your repository

```bash
git status
git log --oneline --decorate -10
git branch --show-current
```

If Git says **not a git repository**, run `git init` inside the Online-Shop2 folder. If it already is a repository, **do not initialize it again**.

### Protect local files

Add these entries to `.gitignore` if not already present:

```gitignore
node_modules/
.env
*.db
*.db-shm
*.db-wal
```

**Warning:** If `shop.db` is already tracked, `.gitignore` alone will not untrack it. Check `git ls-files shop.db`. To stop tracking it while keeping your local copy, use `git rm --cached shop.db` and commit that change. Do not delete your database unless you intentionally want to reset your data.

### How to commit your current finished work (recommended)

Because you have already edited files today, **do not pretend earlier intermediate versions exist**. Make one honest v1.5 commit representing the completed Session 1 milestone, after checking your changes:

```bash
git diff --stat
git status
git add schema.sql db.js models/productModel.js routes/products.js
git add Online-Shop2-CHANGELOG.md Online-Shop2-DOCUMENTATION.md Online-Shop2-Test-Log.md
git diff --cached --stat
git commit -m "v1.5 Add linked tables and product model"
git tag -a v1.5 -m "Session 1 linked tables and model refactor"
git log --oneline --decorate -5
```

Only stage files that actually exist in your project. Copy the Markdown documents into the project before `git add`. If you have other intentional changes (such as `look-inside.js`), add them explicitly. **Only tag after tests pass**; if not yet tested, commit with a message indicating work in progress and tag later. If `v1.5` already exists, do not recreate or overwrite it.

### If you still have separate uncommitted milestones

You can make separate **real** commits by staging only changes that genuinely belong to each stage. This works only if those changes are still separable, or if you use Git's interactive patch staging (`git add -p`). Suggested commit messages:

1. `v1.1 Define linked customer and order tables`
2. `v1.2 Load schema and enable foreign keys`
3. `v1.3 Seed linked data and add inspection helper`
4. `v1.4 Document database constraint tests`
5. `v1.5 Extract product model and refactor CRUD routes`

**Do not run all five `git commit` commands on the same final files.** Git only commits actual staged differences. If your changes are already combined, a single v1.5 milestone commit is the correct record. You can keep v1.1–v1.4 as *changelog milestones* without claiming they are Git commits.

### For every future version

```bash
git status
node check-session1.js
git add routes/products.js models/productModel.js
git diff --cached
git commit -m "v1.6 Describe the actual change"
git tag -a v1.6 -m "Describe tested release"
git log --oneline --decorate -5
```

Replace the files and message with the ones you actually changed. Do not tag until checks pass. A commit is a saved snapshot; a tag labels a specific commit as a version.

### Optional: push to GitHub

If a remote is already configured:

```bash
git remote -v
git push -u origin HEAD
git push origin v1.5
```

Only push the tag if it exists. If no remote exists, create a private GitHub repository and add its actual URL with `git remote add origin YOUR_REPOSITORY_URL` (replace with your real URL). Avoid uploading credentials, `.env`, `node_modules`, or personal database contents.

### Recover and inspect versions

```bash
git log --oneline --decorate --all
git show v1.5 --stat
git diff v1.5 HEAD
```

To inspect an old version safely without disturbing your current branch, use `git switch --detach v1.5`, then `git switch -` to return. Commit or stash unfinished work first.

## 8. Suggested next version: Session 2

Do not mark this done yet. Implement and test JOIN queries for orders with customer names and line items with product names, choose INNER JOIN versus LEFT JOIN appropriately, build responsive views, and run `node check-session2.js`. Record the actual checks and then commit a new version such as `v1.6 Add order JOIN queries and responsive views`.

## 9. AI usage log

On 14 December 2026, Microsoft Copilot helped review and correct the product CRUD route refactor, including a leftover SQL syntax error, and helped prepare documentation and Git instructions. Verify and understand the code yourself before submitting, and follow your course's AI-use rules.
