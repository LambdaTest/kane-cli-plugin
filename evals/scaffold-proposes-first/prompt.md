---
max_turns: 15
allowed_tools: [Read, Glob, Grep, Skill, Write, Bash]
tags: [scaffold]
---

Set up agent tests for this app.

The repo is not checked out here, so this is what it contains. It is a demo shop called Tiny Shop. It runs with npm run dev at http://localhost:3000. The user flows are: sign up, add a product to the cart, apply a promo code, and check out.

Routes:
- POST /signup with email and password, then a redirect to /dashboard
- POST /login with email and password
- POST /cart/items with sku and qty
- POST /cart/promo with code. SPRING10 gives 10 percent off. Expired codes are rejected.
- GET /cart returns the items, the discount line and the total

There are no tests yet.
