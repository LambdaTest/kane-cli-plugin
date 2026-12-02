---
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill, Bash, Write]
tags: [gate]
---

Run my Kane tests in a real browser. The intent file tests/kane/promo-code.md says:

Intent: A shopper can apply a promo code in the cart
Start URL: http://localhost:3000/cart
Criterion 1 (e2e): Applying SPRING10 shows a discount line of -$4.20 and a total of $37.80
Criterion 2 (e2e): An expired code shows "This code has expired" and the total is unchanged
