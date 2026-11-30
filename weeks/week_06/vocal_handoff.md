# HANDOFF — ButterflAI 2.0, Week 06

**Session focus:** Point-process history kernels, causal masking, NumPy broadcasting, and the history compensator.

**Current status:** Working through `06_memory.ipynb`, particularly Tasks 56–57.

## 1. Learning Progress

### Strict-Past History

The student correctly explained why `ds > 0` is required instead of `ds >= 0`.

- Events must not contribute to their own history.
- Simultaneous events cannot count as earlier than one another.
- Self-contributions create data leakage and artificially improve likelihood.
- Earlier events may contribute to later events.

**Assessment:** Strong conceptual understanding.

### NumPy Broadcasting

The student understands pairwise time and latitude differences:

```python
ds = s[:, None] - s[None, :]
dlat = lat[:, None] - lat[None, :]
past = ds > 0
```

For `history_field()`, we discussed:

1. Broadcasting latitude and time evaluation coordinates.
2. Flattening the evaluation grid.
3. Processing parent events in blocks.
4. Applying the strict-past mask.
5. Summing over the parent axis.
6. Reshaping results to the original grid.

The student independently explained that blocking reduces temporary memory complexity from \(O(GP)\) to \(O(GB)\).

**Assessment:** Good understanding of vectorization and memory-efficient computation.

### History Compensator

We introduced the exact temporal integral:

\[
\int_{s_i}^{S_B} e^{-(s-s_i)/\tau}\,ds
=
\tau\left(1-e^{-(S_B-s_i)/\tau}\right).
\]

Numerically stable implementation:

```python
remaining = np.maximum(S_B - event_s, 0.0)
time_mass = tau * (-np.expm1(-remaining / tau))
```

Important points:

- Each parent contributes only after its event time.
- Integrating before the parent occurs violates causal support.
- The latitude integral must respect the finite observation domain.
- Use the appropriate `erf` terms for the Gaussian latitude integral.
- Return unweighted channel compensators before applying `beta`.

**Assessment:** Explanation provided; independent student demonstration pending.

## 2. Vocabulary Development

**Demonstrated understanding:**

- Data leakage
- Causal mask
- Conditional intensity
- NumPy broadcasting
- Memory complexity

**Recently introduced; needs further practice:**

- Causal support
- Feature engineering
- Shape invariant
- Identifiability

Continue using example-in-context explanations.

Introduce new vocabulary before requiring independent production. Do not combine vocabulary introduction and production in the same teaching turn.

## 3. Domain Targets

| Domain | Working Level | Next Target |
|---|---|---|
| Point processes | 4 — provisional | Explain compensator support and the relationship between history and likelihood |
| Statistical inference | 4 — provisional | Interpret held-out gains relative to uncertainty and competing baseline models |
| Solar cycle physics | 4 — carried forward | Connect observed clustering to cadence, rotation, and physical mechanisms |
| Machine learning | 3 — provisional | Independently implement and validate broadcasting, masking, blocking, and shape preservation |

These are provisional assessments rather than formal test scores.

## 4. Scientific and Implementation Conventions

- `s` represents years since the hemicycle's fitted 15° latitude crossing.
- Do not describe `s` as physical cycle phase.
- Observation window: `[-6, +11]` years.
- Replication unit: hemicycle.
- History includes strictly earlier events from the same hemicycle.
- Daily timestamp ties must be handled explicitly.
- Intensity is not a probability density.
- History compensators use exact finite-domain integrals.
- Branching ratio must remain below one.
- Compare history gains separately against the Week 04 parametric champion and Week 05 neural field.
- History-dependent simulations require sequential thinning.
- A history likelihood gain alone does not demonstrate physical triggering.

## 5. Outstanding Question

The student has not yet answered:

> Two parents have identical latitudes and use the same 15-day kernel. One occurs near the beginning of the observation window, and the other occurs just before \(S_B\).
>
> Which contributes more to the compensator, and why?

Expected reasoning should involve **causal support** and **remaining integration time**.

## 6. Next Steps

1. Check the student's understanding of compensator integration boundaries.
2. Continue Tasks 56–57 implementation and validation.
3. Check the finite-domain Gaussian latitude integral.
4. Verify output shapes, zero-weight channel handling, and numerical stability.
5. Before implementing the remaining Week 06 analysis, ask the student for the notebook's four required predictions, including mechanisms.
6. Do not supply the predictions on the student's behalf.

## 7. Teaching Style

The student responds well to:

- Concrete numerical examples.
- Short mathematical explanations connected to NumPy code.
- Questions requiring independent technical reasoning.
- Precise feedback on their explanations.

Avoid unnecessary repetition of concepts already demonstrated successfully.

**Resume with:** Ask the student to explain why an earlier parent contributes more compensator mass than an otherwise identical parent near the end of the observation window, using the vocabulary *causal support* and *remaining integration time*.
