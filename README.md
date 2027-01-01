# Real analysis for every function, in ACL2 with set theory

Can ACL2 prove theorems about an arbitrary function, as Lean does? These books use Matt Kaufmann's
set theory (`projects/set-theory` in ACL2 8.7), where functions and infinite sets are objects. They go
from the rationals to the fundamental theorem of calculus for every continuous function of a real
variable, to power series, with e^x, the sine and the cosine, and to the Lebesgue integral on any measure space.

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
- `extreme-value` (`extreme-values-zfc.lisp`): every f that is continuous on [a, b] has a greatest value
  there.
- `derivative-sum`, `derivative-product`, `derivative-chain` (`derivatives-zfc.lisp`): the rules, for all
  f and g with a derivative at the point; `derivative-poly`: the derivative of every polynomial.
- `rolle`, `mean-value` (`mean-value-zfc.lisp`): for every f that is continuous on [a, b] and has a
  derivative at each inner point, the derivative is (f(b) - f(a)) / (b - a) at some inner point.
- `derivative-nonnegative-rises`, `derivative-zero-constant` (`mean-value-zfc.lisp`): if the derivative is
  at least 0 on (a, b), f does not decrease on [a, b]; if it is 0, f is constant.
- `uniform-continuity` (`uniform-zfc.lisp`): every f that is continuous on [a, b] is uniformly continuous
  there.
- `integral-exists`, `integral-unique` (`integral-zfc.lisp`): every f that is continuous on [a, b] has a
  Riemann integral, and a function has at most one.
- `fundamental-theorem-1`: for every continuous f, the function that takes x to the integral of f from a
  to x has the derivative f(x) at every x of [a, b].
- `fundamental-theorem-2`: for every continuous f, and every continuous g with the derivative f on (a, b),
  the integral of f is g(b) - g(a).
- `integral-of-sum`: the integral of f + g, for all f and g that have one.
- `comparison-test`, `ratio-test` (`series-tests-zfc.lisp`): for every series of real numbers.
- `weierstrass-continuous` (`function-series-zfc.lisp`): if |f_k(y)| <= m(k) for every k and every y in s,
  and the series m converges, the sum of the f_k is continuous wherever every f_k is.
- `derivative-of-series` (`derivative-series-zfc.lisp`): let g_k be the derivative of f_k on [a, b], with
  |g_k| <= m(k) there and m convergent. If the series of the f_k converges at one point of [a, b], it
  converges on all of it, and the derivative of its sum is the sum of the g_k.
- `power-series-derivative` (`power-series-derivative-zfc.lisp`): if |a(k)| <= b s^k for every k and
  s r < 1, the series of the a(k) x^k converges for |x| <= r, and its derivative is the sum of the
  (k+1) a(k+1) x^k. `entire-derivative`: the same on all the reals, when there is such a b for every s > 0.
- `derivative-exp`, `derivative-sin`, `derivative-cos`, `exp-of-sum`, `exp-positive`, `sin-cos-squares`
  (`exponential-laws-zfc.lisp`): e^x, sine and cosine are defined by their power series. Their derivatives
  at every real x are e^x, cos x and -sin x; e^(x+y) = e^x e^y; e^x > 0; sin^2 x + cos^2 x = 1.
- `measure-additive`, `measure-monotone`, `continuity-from-below` (`measure-zfc.lisp`): for every countably
  additive measure on every sigma-algebra of parts of any set.
- `monotone-convergence` (`monotone-convergence-zfc.lisp`): on any measure space, if f_0 <= f_1 <= ... are
  measurable, the Lebesgue integral of their supremum is the supremum of their integrals.
- `integral-of-plus` (`linear-integral-zfc.lisp`): the Lebesgue integral of f + g is the sum of the integrals,
  for all f and g with values from 0 to infinity, f measurable.
- `integral-of-const-on` (`constant-integral-zfc.lisp`): the integral of the function that is c on a and 0
  elsewhere is c mu(a).
- `fatou` (`fatou-zfc.lisp`): the integral of the lower limit of measurable functions is at most the lower
  limit of their integrals.

The functions of the Lebesgue integral take values from 0 to infinity, both included. Such a number is the
set of the rationals below it. `(lebesgue f mu m)` is the supremum of the sums of c mu(a) over the simple
functions at most f, which are finite lists of pairs of a rational c >= 0 and a measurable set a.

The Riemann integral is the classical one: `has-integral f a b v` says that for every eps > 0 there is a
delta > 0 such that the Riemann sum is at most eps away from v, for every partition of [a, b] with pieces
of length at most delta and for every choice of a point in each piece.

The derivative is the classical one: `has-derivative f s x l` says that for every eps > 0 there is a
delta > 0 such that (f(y) - f(x)) / (y - x) is at most eps away from l, for every y in s, other than x,
at most delta away from x. At an inner point of [a, b] it is unique (`derivative-unique`).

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
| `derivatives-zfc.lisp` | The derivative, its rules, and the derivative of a polynomial |
| `extreme-values-zfc.lisp` | The greatest value of a continuous function on [a, b] |
| `mean-value-zfc.lisp` | Rolle's theorem, the mean value theorem, and what the sign of the derivative says |
| `uniform-zfc.lisp` | Uniform continuity |
| `antiderivative-zfc.lisp` | Every continuous function is the derivative of some function |
| `integral-zfc.lisp` | The Riemann integral and the fundamental theorem of calculus |
| `series-zfc.lisp` | Series of real numbers: sum, uniqueness, linear combinations, bounded sums |
| `series-tests-zfc.lisp` | The comparison test and the ratio test |
| `function-series-zfc.lisp` | Sequences of functions and the Weierstrass test |
| `derivative-series-zfc.lisp` | The derivative of a series of functions, term by term |
| `power-series-zfc.lisp` | Powers, power series and bounds for their terms |
| `power-series-derivative-zfc.lisp` | The derivative of a power series |
| `exponential-zfc.lisp` | e^x, sine and cosine: definition, and convergence at every real number |
| `exponential-laws-zfc.lisp` | Their derivatives, values at 0 and first identities |
| `extended-reals-zfc.lisp` | The numbers from 0 to infinity, their sum, and their product by a rational |
| `measure-zfc.lisp` | Sigma-algebras and measures |
| `lebesgue-zfc.lisp` | Measurable functions and the Lebesgue integral |
| `monotone-convergence-zfc.lisp` | The monotone convergence theorem |
| `simple-functions-zfc.lisp` | The algebra of simple functions |
| `additive-integral-zfc.lisp`, `linear-integral-zfc.lisp` | The integral of a sum |
| `constant-integral-zfc.lisp` | The integral of a constant on a set |
| `fatou-zfc.lisp` | Fatou's lemma |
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
- There is no derivative of an inverse or a quotient yet, so there is no logarithm. The number pi, the
  periods of sine and cosine and their sum formulas are not there either. A power series has the radius
  given by a bound b s^k on its coefficients; the formula for the radius is not proved. There are no
  Taylor or Fourier series of a given function.
- The Riemann integral has a <= b, both finite; its existence is proved for continuous functions.
- The Lebesgue measure on the real line is not constructed yet: the theorems hold for every measure, and no
  particular one is given. Functions with negative values, dominated convergence, products of measures and the
  link with the Riemann integral are not there.
- Only the existence of each n-th root is proved, not that it is unique.
- Everything here is in Lean's Mathlib, in more general form (topological and metric spaces) and with
  far more on top of it. There is no equivalent of its type classes: these theorems are about the real
  line only.
- Reals are sets, so ACL2's arithmetic procedures do not apply to them directly. `def-law` and
  `def-linear` prove stated facts; they do not work inside another proof, as Lean's `ring` and
  `linarith` do.

## Certification

Certify `projects/set-theory/top` and `arithmetic-5/top` of the ACL2 books. Then run
`./certify-all.sh /path/to/saved_acl2`. It copies the books to a new folder, certifies all thirty-five and
runs `checks.lsp`, which has fourteen statements that must be accepted and twenty-two false ones that
must be refused. It takes about five minutes. `attempts.log` has every attempt, with the failures.
