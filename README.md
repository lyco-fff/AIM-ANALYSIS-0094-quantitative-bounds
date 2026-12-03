# AIM-ANALYSIS-0094-quantitative-bounds

Quantitative singular-value and capacity bounds for the r-way spanning problem (verification addendum to UnsolvedMath AIM-ANALYSIS-0094 v1.4).

A couple of quick notes on the v1.4 audit: one small technical catch on Theorem 5.1, and a self-contained quantitative follow-up along the lines of Concrete Next Step #4.


**1. Field restriction in Theorem 5.1**

Equivalences (1), (2), (3), and (5) hold over any field $`\mathbb{F}`$, but (4) ($`D(A_1,\dots,A_m) > 0`$ using $`v_i v_i^*`$) really needs $`\mathbb{F} \subseteq \mathbb{C}`$ (e.g., $`\mathbb{Q}, \mathbb{R}, \mathbb{C}`$). That is what guarantees the rank-one Cauchy-Binet expansion is a sum of nonnegative squared moduli $`|\det(\cdot)|^2`$ without characteristic-$`p`$ or sign cancellation. For a quick sanity check, take $`n=1, r=1, m=2`$ with $`v_1 = v_2 = (1)`$ over $`\mathbb{F}_2`$: a valid spanning partition exists, yet $`D(I_2, I_2) = 2 \equiv 0`$.


**2. Quantitative gap version [Concrete Next Step #4]**

Let $`n, r \ge 1`$ and $`V = (v_1, \dots, v_m) \subset \mathbb{C}^n`$ with $`m \ge rn`$, $`q = m - rn \ge 0`$, and $`\|v_i\|_2 \le M`$ (with $`M > 0`$, so $`m M^2 > 0`$). If we put a scalar weight $`\alpha > 0`$ on the filler block,

$$
A_i(\alpha) := (I_r \otimes v_i v_i^*) \oplus (\alpha I_q),
$$

then $`\det\!\left(\sum_{i=1}^m t_i A_i(\alpha)\right) = \det\!\left(\sum_{i=1}^m t_i v_i v_i^*\right)^r \alpha^q \left(\sum_{i=1}^m t_i\right)^q`$. By Cauchy-Binet, the unnormalized mixed discriminant $`D(A(\alpha)) := [t_1 \cdots t_m]\det\!\left(\sum_{i=1}^m t_i A_i(\alpha)\right)`$ expands cleanly as

$$
D(A(\alpha)) = \alpha^q q! \sum_{(S_1,\dots,S_r,R)} \prod_{c=1}^r |\det(V_{S_c})|^2,
$$

where the sum runs over all $`N = \frac{m!}{(n!)^r q!}`$ ordered $`(r+1)`$-tuples of pairwise disjoint subsets partitioning $`[m]`$ with $`|S_c| = n`$ and $`|R| = q`$ (with $`q!`$ coming from $`(\sum_{i=1}^m t_i)^q`$ on $`R`$). The weight $`\alpha^q`$ also factors straight out of Gurvits's capacity:

$$
\operatorname{Cap}(A(\alpha)) = \alpha^q \operatorname{Cap}_r(V), \qquad \operatorname{Cap}_r(V) := \inf_{x > 0} \frac{\det\!\left(\sum_{i=1}^m x_i v_i v_i^*\right)^r \left(\sum_{i=1}^m x_i\right)^q}{x_1 \cdots x_m}.
$$

Since $`p(x) := \det\!\left(\sum_{i=1}^m x_i A_i(\alpha)\right)`$ has all nonnegative coefficients, $`p(x) \ge D(A(\alpha))\, x_1 \cdots x_m`$ for every $`x > 0`$, so $`D(A(\alpha)) \le \operatorname{Cap}(A(\alpha))`$ holds immediately. Combining that with Gurvits's Van der Waerden inequality gives

$$
\frac{m!}{m^m} \operatorname{Cap}_r(V) \le \frac{D(A(\alpha))}{\alpha^q} \le \operatorname{Cap}_r(V).
$$

Once $`\operatorname{span}(V) = \mathbb{C}^n`$ is checked, writing $`x_i = e^{y_i}`$ expresses $`\log \operatorname{Cap}_r(V)`$ as the infimum of an unconstrained smooth convex function on $`\mathbb{R}^m`$ whose gradient only needs $`n \times n`$ matrix inversions, so you never actually have to form the $`m \times m`$ lift.


From volume to conditioning:

Suppose $`\operatorname{Cap}_r(V) > 0`$. Averaging the Cauchy-Binet sum over all $`N = \frac{m!}{(n!)^r q!}`$ ordered partitions cancels both $`q!`$ and $`m!`$, so there is at least one partition $`(S_1,\dots,S_r,R)`$ into $`r`$ disjoint bases with

$$
\Delta := \prod_{c=1}^r |\det(V_{S_c})|^2 \ge \frac{D(A(\alpha))}{\alpha^q q! N} = \frac{(n!)^r}{m!\,\alpha^q} D(A(\alpha)) \ge \frac{(n!)^r}{m^m} \operatorname{Cap}_r(V) > 0.
$$

To get from the product $`\Delta`$ down to each individual basis, we just upper-bound the other $`r-1`$ factors via Hadamard's inequality ($`|\det(V_{S_j})| \le \prod_{i \in S_j} \|v_i\|_2 \le M^n`$):

$$
|\det(V_{S_c})| = \frac{\sqrt{\Delta}}{\prod_{j \ne c} |\det(V_{S_j})|} \ge \frac{\sqrt{\Delta}}{M^{(r-1)n}}.
$$

Write $`\sigma_1 \ge \dots \ge \sigma_n = \sigma_{\min}(V_{S_c})`$ for the singular values of $`V_{S_c}`$. Applying AM-GM to $`\sigma_1^2, \dots, \sigma_{n-1}^2`$ gives $`\prod_{k=1}^{n-1} \sigma_k^2 \le \left(\frac{\|V_{S_c}\|_F^2}{n-1}\right)^{n-1} \le \left(\frac{n}{n-1}\right)^{n-1} M^{2(n-1)} < e M^{2(n-1)}`$ (which also holds trivially at $`n=1`$ since $`1 < e`$). Dividing $`|\det(V_{S_c})| = \sigma_n \prod_{k=1}^{n-1} \sigma_k`$ by $`\sqrt{e}\, M^{n-1}`$ and using $`\sigma_{\max}(V_{S_c}) \le \|V_{S_c}\|_F \le \sqrt{n}\, M`$ yields

$$
\sigma_{\min}(V_{S_c}) \ge \frac{\sqrt{\Delta}}{\sqrt{e}\, M^{rn-1}}, \qquad \kappa(V_{S_c}) \le \frac{\sqrt{en}\, M^{rn}}{\sqrt{\Delta}}.
$$

If we then spread the $`q`$ leftovers evenly across the $`r`$ bases to form a spanning partition $`P_1 \sqcup \dots \sqcup P_r = [m]`$, we have $`V_{P_c} V_{P_c}^* \succeq V_{S_c} V_{S_c}^*`$, so $`\sigma_{\min}`$ only improves (by Weyl monotonicity) and $`\kappa(V_{P_c}) \le \frac{\sqrt{e\lceil m/r \rceil}\, M^{rn}}{\sqrt{\Delta}}`$.


A neat special case (unit-norm tight frames):

When $`V`$ is a unit-norm tight frame ($`\|v_i\|_2 = 1`$, $`\sum_{i=1}^m v_i v_i^* = \frac{m}{n} I_n`$, $`m \ge rn`$), setting $`\alpha = 1/n`$ makes $`\tilde{A}_i := \frac{n}{m} A_i(1/n)`$ immediately doubly stochastic: $`\sum_{i=1}^m \tilde{A}_i = I_m`$ and $`\operatorname{Tr}(\tilde{A}_i) = \frac{n}{m}(r + q/n) = 1`$. The convex log-capacity objective for $`\tilde{A}`$ therefore has gradient $`0`$ at $`y = 0`$, giving $`\operatorname{Cap}(\tilde{A}) = 1`$. By degree-$`m`$ homogeneity of the determinant,

$$
1 = \operatorname{Cap}(\tilde{A}) = \left(\frac{n}{m}\right)^m \left(\frac{1}{n}\right)^q \operatorname{Cap}_r(V) = \frac{n^{rn}}{m^m} \operatorname{Cap}_r(V),
$$

so $`\operatorname{Cap}_r(V) = \frac{m^m}{n^{rn}} > 0`$. Plugging this back into $`\Delta \ge \frac{(n!)^r}{m^m} \operatorname{Cap}_r(V)`$ cancels $`m^m`$ completely and leaves $`\Delta^{1/r} \ge n!/n^n`$, independent of $`m`$.


YES/NO gap & perturbation stability:

On the YES side, if $`V`$ has $`r`$ disjoint bases $`S_1, \dots, S_r`$ with $`\sigma_{\min}(V_{S_c}) \ge \tau > 0`$, their $`r!`$ color permutations $`(S_{\pi(1)}, \dots, S_{\pi(r)}, R)`$ give $`r!`$ distinct terms in the Cauchy-Binet sum, each contributing at least $`\alpha^q q! \tau^{2rn}`$. Using $`\operatorname{Cap}_r(V) \ge D(A(\alpha))/\alpha^q`$, we get

$$
\operatorname{Cap}_r(V) \ge \frac{D(A(\alpha))}{\alpha^q} \ge r!\, q!\, \tau^{2rn}.
$$

For any perturbation $`\tilde{V} = (v_i + \delta v_i)_{i=1}^m`$ with $`\|\delta v_i\|_2 \le \eta < \tau/\sqrt{n}`$, each error block $`E_c = [\delta v_i]_{i \in S_c}`$ satisfies $`\|E_c\|_2 \le \|E_c\|_F \le \sqrt{n}\eta`$, so Weyl's inequality keeps $`\sigma_{\min}(\tilde{V}_{S_c}) \ge \tau - \sqrt{n}\eta > 0`$.

On the NO side, suppose some subset $`J \subseteq [m]`$ and $`0 \le d < n`$ satisfy $`\sigma_{d+1}(V_J) \le \varepsilon`$ ($`\varepsilon^2 \le m M^2`$) with deficiency $`s := r(n-d) - (m - |J|) \ge 1`$. Evaluate the infimum for $`\operatorname{Cap}_r(V)`$ at $`x_i = 1`$ ($`i \in J`$) and $`x_i = t \in (0,1]`$ ($`i \notin J`$), and let $`H(t) := V_J V_J^* + t V_{J^c} V_{J^c}^*`$. Letting $`W \subset \mathbb{C}^n`$ be the span of the top $`d`$ left singular vectors of $`V_J`$, the $`d \times d`$ compression of $`H(t)`$ onto $`W`$ has $`\lambda_{\max} \le \operatorname{Tr}(H(t)) \le m M^2`$, while the $`(n-d) \times (n-d)`$ compression onto $`W^\perp`$ has $`\lambda_{\max} \le \sigma_{d+1}(V_J)^2 + t \operatorname{Tr}(V_{J^c} V_{J^c}^*) \le \varepsilon^2 + t m M^2`$. By Fischer's inequality,

$$
\det H(t) \le (m M^2)^d (\varepsilon^2 + t m M^2)^{n-d}.
$$

Since $`(\sum_{i=1}^m x_i)^q \le m^q`$ and $`\prod_{i=1}^m x_i = t^{m - |J|}`$, choosing $`t = \varepsilon^2 / (m M^2) \in (0,1]`$ when $`\varepsilon > 0`$ and simplifying via $`q + rd + m - |J| = m - s`$ and $`rd + m - |J| = rn - s`$ yields

$$
\frac{D(A(\alpha))}{\alpha^q} \le \operatorname{Cap}_r(V) \le \frac{(m M^2)^{rd} (2\varepsilon^2)^{r(n-d)} m^q}{\bigl(\varepsilon^2 / (m M^2)\bigr)^{m - |J|}} = 2^{r(n-d)} m^{m-s} M^{2(rn-s)} \varepsilon^{2s} = 2^{r(n-d)} m^m M^{2rn} \left(\frac{\varepsilon^2}{m M^2}\right)^s
$$

(and when $`\varepsilon = 0`$, letting $`t \to 0^+`$ gives $`\operatorname{Cap}_r(V) = 0`$, matching the right-hand side).


A quick caveat on algorithms and scope:

At a high level, whenever $`\varepsilon`$ and $`\tau`$ are far enough apart (exponentially separated) that the NO upper bound drops strictly below the YES lower bound, approximating $`\operatorname{Cap}_r(V)`$ separates the two regimes without an exact rank oracle. Turning that into a formal bit-complexity theorem would still require fixing the input encoding, precision, and a bounded box for $`y \in \mathbb{R}^m`$ (since $`\log \operatorname{Cap}_r(V) \to -\infty`$ when $`\operatorname{Cap}_r(V) = 0`$). On the constructive side, viewing the colored-plus-auxiliary choice as partition-matroid determinant maximization points naturally toward the capacity relaxations of Nikolov-Singh (2016) and randomized rounding via log-concave polynomial sampling (Anari-Liu-Oveis Gharan-Vinzant 2019), though those optimize over per-element distributions rather than $`\operatorname{Cap}_r(V)`$ directly, so an end-to-end rounding guarantee here isn't immediate.

Unsurprisingly for determinant-based estimates, the conditioning floor degrades exponentially in $`rn`$; getting dimension-independent spectral bounds stays outside mixed-discriminant methods and back in the Beyond Kadison-Singer / interlacing-polynomials regime.

*(Drafted and formatted LaTeX with AI assistance and verified line-by-line.)*
