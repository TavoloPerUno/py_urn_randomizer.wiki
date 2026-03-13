# Comparison with Other Methods

This page compares urn randomization with other common randomization methods used in clinical trials.

## Summary Table

| Feature | Simple | Block | Stratified Block | Minimization | Urn (Wei 1978) |
|---------|:------:|:-----:|:----------------:|:------------:|:--------------:|
| Balance guarantee | None | Within blocks | Within strata | Strong | Adaptive |
| Predictability | None | High (known block size) | High | Very high | Low |
| Many factors | OK | OK | Poor (many strata) | Good | Good |
| Small trials | Poor balance | Good | Limited strata | Good | Good |
| Large trials | Good (CLT) | Good | Good | Good | Good |
| Mid-study start | Easy | Complex | Complex | Easy | Easy |
| Implementation | Trivial | Simple | Moderate | Moderate | Moderate |

## Detailed Comparisons

### Simple Randomization

**Method**: Fair coin flip (or weighted coin for unequal allocation).

**Pros**:
- Simplest to implement and explain
- Completely unpredictable
- Valid for any sample size

**Cons**:
- No balance guarantee — can produce severely imbalanced groups in small trials
- No factor balance at all

**When to choose**: Large trials (n > 200) where natural convergence is sufficient.

**Urn advantage**: Urn randomization achieves balance while remaining nearly as unpredictable. As the trial grows, urn randomization converges to simple randomization behavior.

---

### Permuted Block Randomization

**Method**: Within fixed-size blocks (e.g., 4 or 6), all treatment permutations are equally likely. This forces exact balance at every block boundary.

**Pros**:
- Guarantees balance at block boundaries
- Simple to implement with pre-generated lists
- Widely understood and accepted by regulators

**Cons**:
- **Predictable**: If the block size is known and the investigator can guess assignments within a block, the last assignment(s) are deterministic
- **Selection bias**: Investigators aware of the pattern may subconsciously (or consciously) influence enrollment timing
- Varying block sizes help but don't eliminate the problem

**When to choose**: When regulatory requirements demand it, or for open-label trials where predictability is less concerning.

**Urn advantage**: Urn randomization is much less predictable. There is no fixed pattern — the probability shifts continuously, making it nearly impossible to guess the next assignment.

---

### Stratified Block Randomization

**Method**: Perform separate block randomization within each stratum (combination of factor levels).

**Pros**:
- Balances treatment assignments within each factor combination
- Combines the strengths of stratification and blocking

**Cons**:
- **Combinatorial explosion**: With k factors having l levels each, there are l^k strata. Example: 4 factors with 3 levels each = 81 strata. Many strata will have very few participants.
- **Incomplete blocks**: Many strata will end mid-block, losing the balance guarantee
- **Practical limit**: Usually feasible for 2–3 factors only
- Inherits the predictability problem from block randomization

**When to choose**: Small number of critical factors (1–3) that must be perfectly balanced.

**Urn advantage**: Urn randomization handles many factors naturally without the combinatorial problem. Each factor gets its own urn, and the algorithm selects the most imbalanced urn for correction.

---

### Minimization (Pocock & Simon, 1975)

**Method**: For each new participant, calculate how the overall factor balance would change under each possible treatment assignment. Assign the treatment that minimizes imbalance (usually with a random component, e.g., 80% probability for the best arm).

**Pros**:
- Achieves the **best overall balance** of any method
- Handles many factors well
- Can be started mid-trial

**Cons**:
- **Highly predictable**: With a high deterministic component (or p=1), the next assignment is often certain
- **Selection bias risk**: Even with p=0.8, the favored arm is usually obvious
- More complex to implement correctly
- The "optimal" assignment depends on the chosen imbalance metric, which can be debated

**When to choose**: When perfect factor balance is the top priority and blinding is strong enough to prevent selection bias.

**Urn advantage**: Urn randomization trades a small amount of balance for substantially better unpredictability. The probabilistic urn mechanism doesn't reveal which treatment is "needed" next — it only shifts probabilities gradually.

---

### Biased Coin (Efron, 1971)

**Method**: When groups are balanced, flip a fair coin. When one group is smaller, use a biased coin (e.g., 2/3 probability) favoring the smaller group.

**Pros**:
- Simple adaptive mechanism
- Less predictable than block randomization
- Corrects imbalance without being deterministic

**Cons**:
- Only balances overall treatment counts — **does not handle prognostic factors**
- Binary bias (balanced vs. imbalanced) is coarse

**When to choose**: When factor balance isn't needed and you want something better than simple randomization.

**Urn advantage**: Urn randomization generalizes the biased coin concept to multiple treatments and multiple factors. The urn is essentially a multi-armed, multi-factor biased coin with smooth probability transitions.

---

## When to Use Urn Randomization

Urn randomization is a strong default choice when:

1. **You have 3+ prognostic factors** — stratified methods become impractical
2. **Unpredictability matters** — open-label trials, unblinded investigators
3. **The trial is small to moderate** (n < 200) — where simple randomization may produce imbalance
4. **You need to start mid-enrollment** — the urn adapts to existing assignments
5. **Subgroup analyses are planned** — factor balance improves power for subgroup comparisons
6. **Interim analyses are planned** — balance at any point improves interim estimates

## When to Consider Alternatives

- **Regulatory requirement for blocks**: Some IRBs or regulators specifically require block randomization. In this case, use permuted blocks with varying sizes.
- **Perfect balance is critical**: If the study design requires exact balance (e.g., crossover with period effects), minimization may be more appropriate.
- **Very large trial**: With n > 500 and few factors, simple randomization may be sufficient and is the least controversial.

## References

- Wei, L.J. (1978). The Adaptive Biased Coin Design for Sequential Experiments. *Annals of Statistics*, 6(1), 92–100.
- Efron, B. (1971). Forcing a Sequential Experiment to be Balanced. *Biometrika*, 58(3), 403–417.
- Pocock, S.J. & Simon, R. (1975). Sequential Treatment Assignment with Balancing for Prognostic Factors in the Controlled Clinical Trial. *Biometrics*, 31(1), 103–115.
- Rosenberger, W.F. & Lachin, J.M. (2015). *Randomization in Clinical Trials: Theory and Practice*. Wiley.
