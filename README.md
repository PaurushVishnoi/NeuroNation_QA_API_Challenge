# QA API Challenge – Notes

This collection exercises the endpoints described in the prompt and contains tests for both
**expected behavior** and **likely bugs/inconsistencies**. It is designed to be run top-to-bottom.

## How to run
1. Import `QA_API_Env.postman_environment.json` and `QA_API_Challenge.postman_collection.json` into Postman.
2. Select the `QA API Env` environment.
3. Run the collection with the Collection Runner. It self-seeds users using random emails.
4. Inspect the **Test Results** tab for failures; each failed test indicates a bug or deviation.

## What the tests validate
- `/products` returns an array with `id, name, price, stock`; `stock >= 0`, `price >= 0`, IDs unique.
- `/products?name=<exact>` is **case-sensitive** exact match (uppercased negative case ensures empty results).
- `/products/:id` mirrors the same fields and, when `isDetailed === true`, includes `description`.
- `/register` works for new users; duplicate registration returns 400/409.
- `/login` returns a `token`; wrong password returns 401.
- `/orders` requires auth; validates that the `total` equals the sum of product prices; rejects empty product arrays; rejects unknown product IDs.
- `/orders` scoping: each user only sees their own orders. An order cannot be fetched by a different user (expects 403/404).
- Robustness: search param with SQLi-like input should not crash the API (no HTTP 500).

## Interpreting results
- Any negative stock or price -> **bug** against spec.
- `/products?name` returning items for different-case input -> **bug** (matching must be case-sensitive).
- `/products/:id` not including `description` when `isDetailed === true` -> **bug**.
- `/orders` total not equal to sum of prices -> **bug**.
- Ability to view another user's order -> **security bug**.
- 200 OK for unknown product IDs or empty product list -> **bug**.
- Missing 401s where auth is required -> **bug**.

## Tips
- If the instance resets, simply re-run the collection; it generates fresh users each time.
- You can change the product IDs used for the order by editing environment variables after `/products` runs.
