# Real analysis for every function, in ACL2 with set theory

Can ACL2 prove theorems about an arbitrary function, as Lean does? These books use Matt Kaufmann's
set theory (`projects/set-theory` in ACL2 8.7), where functions and infinite sets are objects. They go
from the rationals to the intermediate value theorem for every continuous function of a real variable.

Written by Claude (Anthropic), at Pablo Cayuela's request. Checked by plain ACL2 8.7, not ACL2(r). No
skip-proofs, defaxiom or trust tags.

## Main theorems

- `reals-are-a-complete-ordered-field` (`order-zfc.lisp`): all the axioms, in one theorem.
- `continuous-on-compose`, `continuous-on-f+`, `continuous-on-f*` (`functions-zfc.lisp`): for all f and
  g that are continuous on a set of reals, the composition, the sum and the product are.
- `intermediate-value` (`intermediate-value-zfc.lisp`): every f that is continuous on [a, b] takes there
  every value c with f(a) <= c <= f(b).
- `every-root-exists` (`roots-zfc.lisp`): for every n >= 1 and every real y >= 0 there is a real x >= 0
  with x^n = y.
- `polynomial-root` (`roots-zfc.lisp`): a polynomial with real coefficients that is at most 0 at a and at
  least 0 at b has a root between them.

## Books, in order

| Book | Content |
|---|---|
| `continuity-zfc.lisp` | Continuity of functions from Q to Q, as objects: composition, sum, lists of functions |
| `uses-zfc.lisp` | Concrete functions with parameters, such as (ax + b)^2 |
| `reals-zfc.lisp` | Reals as Dedekind cuts, and the supremum of a set of reals |
| `sequences-zfc.lisp` | Sequences of rationals, convergence to a real, order of the limits |
| `limits-zfc.lisp` | Every Cauchy sequence of rationals converges. Each real is approximated by rationals |
| `field-zfc.lisp` | Sum, product and opposite. `def-law` proves an algebraic identity in one line |
| `order-zfc.lisp` | Inverse, order, and the theorem that the reals are a complete ordered field |
| `linear-zfc.lisp` | `def-linear` proves that a linear inequality follows from others, in one line |
| `functions-zfc.lisp` | Functions of a real variable and continuity on any set of reals |
| `intermediate-value-zfc.lisp` | The intermediate value theorem |
| `roots-zfc.lisp` | Roots of every order, and polynomials |
| `baseline.lisp` | The continuity of (ax + b)^2 over Q in the usual way, by functional instance, to compare: 18 lines against 3 |

## Example

    (include-book "projects/set-theory/portcullis" :dir :system)
    (include-book "roots-zfc")
    (include-book "arithmetic-5/top" :dir :system)
    (in-package "ZF")
    (def-law diff-squares (x y) (r* (r+ x (r- y)) (r+ x y)) (r+ (r* x x) (r- (r* y y))))
    (defthmf square-root-of-two (has-root 2 (below 2)))

`(below q)` is the real number of the rational q. `r+`, `r*`, `r-`, `r/` and `r<=` are the operations
and the order of the reals.

## Limits

- Every theorem has hypotheses such as `(zfc)`. ACL2 does not prove that they can hold: that rests on
  Kaufmann's argument in the documentation topic `zfc-model`, made for ACL2 and not for ACL2(r). So
  these books must not be mixed with ACL2(r) ones.
- There are no derivatives, integrals or series of real functions yet. e^x, sine and the function
  "n-th root" are not defined; only the existence of each root is proved, not that it is unique.
- Everything here is in Lean's Mathlib, in more general form (topological and metric spaces) and with
  far more on top of it. There is no equivalent of its type classes: these theorems are about the real
  line only.
- Reals are sets, so ACL2's arithmetic procedures do not apply to them directly. `def-law` and
  `def-linear` prove stated facts; they do not work inside another proof, as Lean's `ring` and
  `linarith` do.

## Certification

Certify `projects/set-theory/top` and `arithmetic-5/top` of the ACL2 books. Then run
`./certify-all.sh /path/to/saved_acl2`. It copies the books to a new folder, certifies all twelve and
runs `checks.lsp`, which has six statements that must be accepted and seven false ones that
must be refused. It takes about a minute and a half. `attempts.log` has every attempt, with the failures.
