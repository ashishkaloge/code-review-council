# How a Git diff becomes a review report

Two scripted reviewers check a change to `cart.js`. They agree on two
findings, disagree on one and cite one line outside the diff.

## Check the report offline

From the root of a [source checkout](../CONTRIBUTING.md), run this test
with Node.js 20 or newer. It reads the diff below and compares the council's
Markdown output with the report on this page. It never starts Claude Code or
Codex.

```bash
node --test --test-name-pattern="cart report" tests/council.test.js
```

## What the reviewers saw

```diff
diff --git a/cart.js b/cart.js
--- a/cart.js
+++ b/cart.js
@@ -1,5 +1,5 @@
 export function total(items, discount) {
   let sum = 0;
-  for (let i = 0; i < items.length; i++) sum += items[i].price;
-  return sum;
+  for (let i = 0; i <= items.length; i++) sum += items[i].price * items[i].qty;
+  return sum - (sum * discount) / 100;
 }
```

| Location | What happened | JSON field |
| --- | --- | --- |
| `cart.js:3` | Both reviewers reported the same loop bug independently. No vote was needed. | `confirmed` |
| `cart.js:4` | Claude reported the discount issue and Codex voted to confirm it. | `confirmed` |
| `cart.js:1` | The function name appears in the diff as context. Codex suggested a rename and Claude rejected it. | `unconfirmed` |
| `cart.js:99` | The line is outside the diff, so the council dropped the finding before voting. | `unanchored` |

Confirmation measures agreement. To check the loop bug yourself, trace an
empty cart. The loop starts at zero, so `0 <= 0` passes and `items[0].price`
throws before the discount calculation runs.

---

## Code review council: 2 confirmed findings

Reviewers: claude, codex. Diff: 1 file, +2 -2. Time: 0s. A finding needs 2 reviewers to agree.

| # | Severity | Location | Finding |
| --- | --- | --- | --- |
| 1 | high | `cart.js:3` | Loop reads one item past the end |
| 2 | medium | `cart.js:4` | Discount is not bounded |

### 1. Loop reads one item past the end

`cart.js:3`, high. Found independently by claude, codex.

The loop runs once past the last item. Reading its price throws a TypeError.

### 2. Discount is not bounded

`cart.js:4`, medium. Found by claude; confirmed by codex.

Once the loop is fixed, a discount above 100 percent can turn a positive total negative.

<details><summary>1 unconfirmed (required agreement not reached)</summary>

- `cart.js:1` low: Rename total to computeTotal (found by codex; rejected by claude)

</details>

1 finding was dropped for citing a line outside the diff.
