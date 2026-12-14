# Online-Shop2 Test Log

**Project:** Online-Shop2  
**Tester:** Logan Matambanadzo  
**Date:** 14 December 2026  
**Environment:** VS Code terminal, Node.js, SQLite database (`./db`)

## Test Results

### Test 7: Reject an order with an invalid customer

| Field | Details |
|---|---|
| Test ID | 7 |
| Purpose | Check that an order cannot be created for a customer who does not exist. |
| Tool | `node -e` in the VS Code terminal |
| Test data | `customer_id = 99` (customer does not exist) |
| Expected result | `FOREIGN KEY constraint failed`; the order is not saved. |
| Actual result | `FOREIGN KEY constraint failed`; |
| Pass/Fail | Pass |

**Command:**

```bash
node -e "require('./db').prepare('INSERT INTO orders (customer_id) VALUES (99)').run()"
```

### Test 8: Reject an order item with zero quantity

| Field | Details |
|---|---|
| Test ID | 8 |
| Purpose | Check that an order item cannot have a quantity of zero. |
| Tool | `node -e` in the VS Code terminal |
| Test data | `order_id = 1`, `product_id = 1`, `quantity = 0`, `price = 24.99` |
| Expected result | `CHECK constraint failed`; the order item is not saved. |
| Actual result | `CHECK constraint failed` |
| Pass/Fail | Pass |

**Command:**

```bash
node -e "require('./db').prepare('INSERT INTO order_items (order_id, product_id, quantity, price) VALUES (1, 1, 0, 24.99)').run()"
```

## Automated Check

Run:

```bash
node check-session1.js
```

**Expected result:** Checks 7 and 8 show ✔ when both constraints work.  
**Actual result:** Pass

## Summary

These are **negative tests**: an error is the expected successful outcome because the database should reject invalid data. Confirm that no invalid records were inserted before marking each test as passed.

## Additional Tests

Template for each new test:

### Test [number]: [test name]

| Field | Details |
|---|---|
| Test ID | |
| Purpose | |
| Tool | |
| Test data | |
| Expected result | |
| Actual result | |
| Pass/Fail | |

**Command or steps:**

```text
Command or steps here
```

**Evidence / notes:**

