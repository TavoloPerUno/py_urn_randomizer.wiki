# How Urn Randomization Works

Urn randomization (Wei, 1978) is an adaptive biased coin design for clinical trials. It dynamically adjusts the probability of treatment assignment to maintain balance across prognostic factors without being deterministic.

## The Intuition

Imagine a physical urn containing colored balls — one color per treatment arm. To assign a participant, you draw a ball at random. After each draw, you put balls back in a way that favors the underrepresented treatment. Over time, this self-correcting mechanism keeps groups balanced.

## Algorithm Step by Step

Given a study with treatments `[A, B]`, factors `{sex: [M, F], age: [young, old]}`, and parameters `w=1, alpha=0, beta=1`:

### 1. Build the urns

Each factor level gets its own urn (one per factor–level pair, not per cross-product combination). For example:

| Urn | Factor | Level | Balls for A | Balls for B |
|-----|--------|-------|:-----------:|:-----------:|
| 1 | sex | M | 1 | 1 |
| 2 | sex | F | 1 | 1 |
| 3 | age | young | 1 | 1 |
| 4 | age | old | 1 | 1 |

Initially, each urn starts with `w` balls per treatment (here, 1 each).

### 2. A participant arrives

Suppose participant P001 is `sex=M, age=young`. This maps to **Urn 1** (sex=M) and **Urn 3** (age=young). The system selects one of these urns based on imbalance (see step 6).

### 3. Draw a ball

Urn 1 has `[A:1, B:1]`. The probability of each treatment is 50/50. Say the draw yields **Treatment A**.

### 4. Update the urn

In Wei's formulation, the drawn ball is **replaced** before any additional balls are added. After assigning Treatment A:
1. Return the drawn ball to the urn (replacement).
2. Add `alpha` (0) balls of Treatment A (the assigned arm).
3. Add `beta` (1) ball of Treatment B (the unassigned arm).

In this example, the drawn A-ball is replaced (A stays at 1), then 0 A-balls and 1 B-ball are added, so Urn 1 is now `[A:1, B:2]`.

### 5. Next participant in the same stratum

Participant P002 is also `sex=M, age=young`. Urn 1 has `[A:1, B:2]`, so:
- P(A) = 1/3 = 33%
- P(B) = 2/3 = 67%

Treatment B is now more likely, naturally correcting the imbalance from the first draw.

### 6. Selecting among multiple urns

When a participant's factors span multiple urns (one per factor level), the system calculates an **imbalance score** `d` for each urn and selects the urn with the highest imbalance. This focuses the adaptive correction where it's needed most.

> **Note:** This multi-urn selection with imbalance metrics is an implementation extension beyond Wei's original single-urn design.

The imbalance metric `D` can be:
- **range**: `(max - min) / total` — simple spread
- **variance**: variance of ball proportions — sensitive to any deviation
- **chisquare**: chi-square statistic — the default, good general-purpose choice

## Parameters Explained

| Parameter | What it controls | Typical values |
|-----------|-----------------|----------------|
| `w` | Starting balls per treatment | 1 |
| `alpha` | Reward for assigned treatment | 0 |
| `beta` | Reward for unassigned treatments | 1 |
| `D` | Imbalance metric | `chisquare` |
| `urn_selection` | How to pick among urns | `method1` |

### Effect of alpha and beta

The ratio of `alpha` to `beta` controls how aggressively the urn corrects imbalances:

- **`alpha=0, beta=1`** (default): Only the unassigned treatment gets balls. Strong correction — the underrepresented arm becomes increasingly likely.
- **`alpha=1, beta=1`**: Both arms get balls equally. The urn grows but probabilities stay closer to 50/50. Weaker correction, more like simple randomization.
- **`alpha=0, beta=0`**: The urn composition never changes after the initial setup. Each draw is independent with equal probability — equivalent to simple randomization.

## Reproducibility

The system uses NumPy's PCG64 pseudo-random number generator seeded with `starting_seed`. After each randomization, the full RNG state is saved to the database alongside the participant record. This means:

1. Given the same seed and the same sequence of participants, the system produces identical assignments.
2. The RNG state can be audited — you can verify that each assignment follows from the previous state.
3. If you need to replay or validate the randomization sequence, the stored states make this possible.

## Why Urn Randomization?

Wei & Lachin (1988) characterized the urn design as "a compromise between designs that yield perfect balance in treatment assignments and complete randomization which eliminates experimental bias." Specifically:

### vs. Simple Randomization
Simple randomization can produce imbalanced groups, especially in small trials (Efron, 1971). Urn randomization actively corrects imbalances in the early phase while converging toward simple randomization behavior as the trial grows (Wei & Lachin, 1988).

### vs. Block Randomization
Permuted block randomization forces exact balance at block boundaries but has a high proportion of deterministic assignments — if the block size is known, the last assignment(s) in a block can be predicted with certainty (Berger et al., 2003; Zhao et al., 2012). The urn design "is not as vulnerable to experimental bias as are other restricted randomization procedures" (Wei & Lachin, 1988) because it has no deterministic assignments.

### vs. Stratified Randomization
Stratified block randomization handles a few factors well but "begins to fail when the number of blocks approaches half the sample size" (Kalish & Begg, 1985). Urn randomization handles many factors naturally through per-factor urns without combinatorial explosion.

### vs. Minimization
Minimization (Pocock & Simon, 1975) achieves the strongest overall balance but treatment assignments can become highly predictable (Scott et al., 2002), particularly with a high deterministic component. Urn randomization offers a different balance–randomness tradeoff with lower predictability and stronger theoretical properties for inference (Wei & Lachin, 1988).

See [[Comparison with Other Methods]] for a detailed comparison table with full references.

## References

- Wei, L.J. (1978). An Application of an Urn Model to the Design of Sequential Controlled Clinical Trials. *Journal of the American Statistical Association*, 73(363), 559–563.
- Wei, L.J. & Lachin, J.M. (1988). Properties of the urn randomization in clinical trials. *Controlled Clinical Trials*, 9(4), 345–364.
- Efron, B. (1971). Forcing a Sequential Experiment to be Balanced. *Biometrika*, 58(3), 403–417.
- Berger, V.W., Ivanova, A., & Deloria-Knoll, M. (2003). Minimizing predictability while retaining balance through the use of less restrictive randomization procedures. *Statistics in Medicine*, 22(19), 3017–3028.
- Pocock, S.J. & Simon, R. (1975). Sequential Treatment Assignment with Balancing for Prognostic Factors in the Controlled Clinical Trial. *Biometrics*, 31(1), 103–115.
- Zhao, W., Weng, Y., Wu, Q., & Palesch, Y. (2012). Quantitative comparison of randomization designs in sequential clinical trials based on treatment balance and allocation randomness. *Pharmaceutical Statistics*, 11(1), 39–48.
- Kalish, L.A. & Begg, C.B. (1985). Treatment allocation methods in clinical trials: A review. *Statistics in Medicine*, 4(2), 129–144.
- Scott, N.W., McPherson, G.C., Ramsay, C.R., & Campbell, M.K. (2002). The method of minimization for allocation to clinical trials: A review. *Controlled Clinical Trials*, 23(6), 662–674.
