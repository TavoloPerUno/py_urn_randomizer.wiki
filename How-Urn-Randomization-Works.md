# How Urn Randomization Works

Urn randomization (Wei, 1978) is an adaptive biased coin design for clinical trials. It dynamically adjusts the probability of treatment assignment to maintain balance across prognostic factors without being deterministic.

## The Intuition

Imagine a physical urn containing colored balls — one color per treatment arm. To assign a participant, you draw a ball at random. After each draw, you put balls back in a way that favors the underrepresented treatment. Over time, this self-correcting mechanism keeps groups balanced.

## Algorithm Step by Step

Given a study with treatments `[A, B]`, factors `{sex: [M, F], age: [young, old]}`, and parameters `w=1, alpha=0, beta=1`:

### 1. Build the urns

Each unique combination of factor levels gets its own urn. For example:

| Urn | sex | age | Balls for A | Balls for B |
|-----|-----|-----|:-----------:|:-----------:|
| 1 | M | young | 1 | 1 |
| 2 | M | old | 1 | 1 |
| 3 | F | young | 1 | 1 |
| 4 | F | old | 1 | 1 |

Initially, each urn starts with `w` balls per treatment (here, 1 each).

### 2. A participant arrives

Suppose participant P001 is `sex=M, age=young`. This maps to **Urn 1**.

### 3. Draw a ball

Urn 1 has `[A:1, B:1]`. The probability of each treatment is 50/50. Say the draw yields **Treatment A**.

### 4. Update the urn

After assigning Treatment A:
- Add `alpha` (0) balls of Treatment A (the assigned arm)
- Add `beta` (1) ball of Treatment B (the unassigned arm)

Urn 1 is now `[A:1, B:2]`.

### 5. Next participant in the same stratum

Participant P002 is also `sex=M, age=young`. Urn 1 has `[A:1, B:2]`, so:
- P(A) = 1/3 = 33%
- P(B) = 2/3 = 67%

Treatment B is now more likely, naturally correcting the imbalance from the first draw.

### 6. Selecting among multiple urns

When a participant's factors span multiple urns (one per factor, not per combination), the system calculates an **imbalance score** `d` for each urn and selects the urn with the highest imbalance. This focuses the adaptive correction where it's needed most.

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
- **`alpha=0, beta=0`**: No balls added. The urn depletes over time. Approaches a deterministic alternating pattern.

## Reproducibility

The system uses NumPy's PCG64 pseudo-random number generator seeded with `starting_seed`. After each randomization, the full RNG state is saved to the database alongside the participant record. This means:

1. Given the same seed and the same sequence of participants, the system produces identical assignments.
2. The RNG state can be audited — you can verify that each assignment follows from the previous state.
3. If you need to replay or validate the randomization sequence, the stored states make this possible.

## Why Urn Randomization?

### vs. Simple Randomization
Simple randomization (fair coin flip) can produce imbalanced groups, especially in small trials. Urn randomization actively corrects imbalances.

### vs. Block Randomization
Block randomization forces exact balance within fixed-size blocks but is predictable — if the block size is known, the last assignment in a block is deterministic. Urn randomization is less predictable while still achieving balance.

### vs. Stratified Randomization
Stratified randomization handles a few factors well but becomes impractical with many factors (combinatorial explosion of strata). Urn randomization handles many factors naturally through per-factor urns.

### vs. Minimization
Minimization achieves the best balance but is highly predictable (often deterministic). Urn randomization trades slightly less balance for better unpredictability.

See [[Comparison with Other Methods]] for a detailed comparison table.

## Reference

> Wei, L.J. (1978). The Adaptive Biased Coin Design for Sequential Experiments. *Annals of Statistics*, 6(1), 92–100. [doi:10.1214/aos/1176344068](https://doi.org/10.1214/aos/1176344068)
