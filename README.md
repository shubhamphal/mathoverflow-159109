# Gradient-Like Dynamical Systems and Unstable Limit Sets (MathOverflow 159109)

This repository provides a complete, self-contained Lean 4 disproof and sharp dimension classification of [MathOverflow question 159109](https://mathoverflow.net/questions/159109) (posed by user31317 on March 1, 2014), together with the companion 12-page AMS paper in [`paper/mathoverflow_159109.pdf`](paper/mathoverflow_159109.pdf) ([LaTeX source](paper/mathoverflow_159109.tex)).

## Mathematical summary

Let $\dot{x} = f(x)$ be an autonomous differential equation on $\mathbb{R}^n$ generating a complete continuous forward semiflow $\Phi : \mathbb{R}^n \times [0, \infty) \to \mathbb{R}^n$ and admitting a globally Frechet-differentiable strict Lyapunov function $V : \mathbb{R}^n \to \mathbb{R}$ satisfying $dV(x)(f(x)) < 0$ whenever $f(x) \ne 0$. An equilibrium $p \in \mathbb{R}^n$ ($f(p) = 0$) is *linearly unstable* if $df(p)$ has a complex eigenvalue with strictly positive real part. MathOverflow question 159109 asks whether the unstable omega-limit basin $\mathcal{B}_\omega(f, \Phi) = \{x \in \mathbb{R}^n : \omega_\Phi(x) \text{ contains a linearly unstable equilibrium of } f\}$ must always have $n$-dimensional Lebesgue measure zero.

Over five foundational Mathlib imports, we answer the question in the negative for every $n \ge 3$ with explicit rational polynomials $(f_n, V_n)$ ($\deg f_n = 7$, $\deg V_n = 8$) and establish the complete positive theory and exact dimension threshold $n \le 2$:

1. **Real-analytic polynomial counterexample for all $n \ge 3$** (`Mathoverflow159109.smooth_counterexample_of_ge_three`): With $\rho(x) = \frac{1}{2}(x_0^2 + x_1^2 - 1)$ and $V_n(x) = 2 x_2^2 + \frac{1}{4}\rho(x)^4 - \frac{1}{2}\rho(x)^2(x_0 - 7/8) + \frac{1}{2}\sum_{j=3}^{n-1} x_j^2$, adding rotational drift $x_2^2(-x_1, x_0)$ and critical damping $f_{n,2}(x) = -\frac{1}{2} x_2^3 - \frac{1}{4}(1 + x_1^2)\rho(x)^2 x_2$ yields an exact sum-of-squares dissipation identity, a global forward semiflow $\Phi_n$, and a nonempty open basin $U_n = \{|\rho(x)| < 10^{-3},\ x_2 > 1\}$ of infinite Lebesgue measure on which an oscillating gauge functional proves $|\rho(t)| \le 10^{-2} e^{-t/16}$ and $\omega_{\Phi_n}(x) = S^1 \times \{0\}^{n-2}$, containing the open linearly unstable arc $\cos\theta > 7/8$ (radial eigenvalue $\cos\theta - 7/8 > 0$).
2. **Disproof of MathOverflow 159109** (`Mathoverflow159109.mathoverflow_159109`): Direct negation of MathOverflow question 159109 (specializing $n = 3$).
3. **All-dimension null measure for convergent orbits and isolated unstable equilibria** (`Mathoverflow159109.measure_zero_convergent_of_contDiff`, `Mathoverflow159109.measure_zero_isolated_of_contDiff`): For every $n \ge 0$ and every $C^1$ forward semiflow on $\mathbb{R}^n$ (without Lyapunov or isolation assumptions), $\{x : \Phi(x, t) \to p \text{ for some unstable equilibrium } p\}$ has Lebesgue measure zero; with a strict Lyapunov function, the omega-limit basin of all isolated unstable equilibria likewise has measure zero (without boundedness assumptions).
4. **Low-dimensional positivity and exact dimension dichotomy** (`Mathoverflow159109.measure_zero_of_le_one`, `Mathoverflow159109.measure_zero_dim_two_of_contDiff`, `Mathoverflow159109.smooth_dimension_dichotomy`): The unstable omega-limit basin has measure zero unconditionally for $n \le 1$ and for every planar $C^1$ gradient-like forward semiflow (allowing non-isolated continua of equilibria and unbounded orbits), so both the $C^1$ and $C^\infty$ assertions hold in $\mathbb{R}^n$ if and only if $n \le 2$.

## Repository layout

- `Mathoverflow159109.lean` (7,069 lines): Complete, self-contained formalization (namespace `Mathoverflow159109`, 132 declarations: 12 public, 120 private) over five Mathlib imports, with zero `sorry`, zero `decide` or `native_decide`, zero heartbeat overrides, and strictly standard axioms (`propext`, `Classical.choice`, `Quot.sound`).
- `Challenge.lean` (146 lines), `Solution.lean` (3 lines), `comparator.json`: Challenge/solution interface verifying all seven exported theorems via [`leanprover/comparator`](https://github.com/leanprover/comparator).
- `paper/mathoverflow_159109.tex`, `paper/mathoverflow_159109.pdf`: Self-contained 12-page AMS mathematical paper aligned declaration-by-declaration with `Mathoverflow159109.lean`.
- `formalization.yaml`: Palomar `v0.4` formalization manifest.
- `lean-toolchain`, `lakefile.toml`, `lake-manifest.json`: Lean `v4.35.0-rc2` and Mathlib build configuration.

## Building and verifying

```bash
lake exe cache get
lake build
python3 scripts/check-lean-sources.py
ruby scripts/validate-formalization.rb formalization.yaml
```

## Authors and license

Authored by Shubham Milind Phal and Gemini (Google DeepMind), and released under the [Apache License 2.0](LICENSE).
