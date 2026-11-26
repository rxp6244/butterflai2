# HANDOFF — Week 05: Neural Fields and Solar Butterfly Diagrams

**Session status:** Wrapped up. Tasks 54–55 discussed conceptually; implementation and results not verified.

**Learning style:** Example-in-context  
**Next anchor:** Automatic differentiation

## 1. Vocabulary Progress

| Domain | Level | Current Anchor |
|---|---|---|
| Point processes | 4 | Likelihood decomposition |
| Statistical inference | 4 | Likelihood decomposition |
| Solar cycle physics | 4 | Waldmeier effect |
| Machine learning | 2 (provisional) | Automatic differentiation |

### Point Processes

**Deployed terms:**
- Point-process likelihood
- Intensity integral
- Marginal intensity
- Integral normalization
- Peak normalization
- Conditional-latitude density
- Time-rescaling
- Temporal KS
- Event counts
- Model-based simulation check

**Open terms:**
- Thinning
- Posterior predictive check
- Residual analysis

### Statistical Inference

**Deployed terms:**
- Ablation
- Leaderboard
- Generalization
- Overfitting
- Model selection
- Held-out likelihood
- Paired comparison
- Standard error
- Replication unit
- Identifiability
- Information leakage
- Controlled ablation
- Model-selection bias
- Statistical tie

**Learner evidence:**

> "We would need to see a clear improvement in held-out likelihood to say it generalizes better."

**Open terms:**
- Paired standard error
- Parameter stability
- Independent evaluation
- Sampling variability

### Solar Cycle Physics

**Deployed terms:**
- Hemicycle
- Latitude profile
- Belt width
- Amplitude-dependent width
- Latent magnetic belt
- Threshold-emission model
- Latitude centroid
- Latitude spread
- Amplitude-dependent response
- Envelope peak

**Learner evidence:**

> "Stronger hemicycles seem to reach their envelope peak earlier, while the Week 03 baseline predicts almost the same peak time regardless of amplitude."

**Introduced but not independently deployed:**
- Waldmeier effect

**Open terms:**
- Physical causation
- Hemispheric parameter pooling

### Machine Learning

**Deployed terms:**
- Neural field
- Initialization
- Warm start
- Training likelihood
- Held-out likelihood
- Overfitting
- Learned representation

**Learner evidence:**

> "The warm-start initialization gives the network a good starting point based on the Week 4 model, but that doesn't mean it has actually learned better patterns."

**Introduced but not independently deployed:**
- Automatic differentiation
- Gradient descent
- Epoch
- Validation set

**Open terms:**
- Tensor
- Activation function
- Adam optimizer
- Learning rate
- Conditioning
- FiLM
- Seed variability

---

## 2. Week 05 Conceptual Understanding

### Controlled Comparison

Replace the parametric latent field \(B\) with a neural field while keeping the following fixed:

- Emission mechanism
- Point-process likelihood
- Quadrature mesh
- Observation window
- Evaluation folds

This isolates the effect of changing the representation of \(B\).

### Overfitting and Generalization

A better training likelihood does not establish better generalization.

If the neural field's held-out improvement is smaller than the variability across random seeds, the comparison is treated as a statistical tie.

### Warm-Start Initialization

Initialization near the parametric belt provides a useful starting point.

It does not prove that the neural network learns a better predictive pattern.

The final field must be evaluated using held-out likelihood and comparisons with observed emergence patterns.

### Task 54 — Model-Based Simulation Check

**Proposed approach:**

1. Simulate held-out emergence events using the neural network's predicted intensity.
2. Compare observed, Week 04 champion, and neural butterfly diagrams.
3. Compare predicted and observed event counts.
4. Compare latitude centroids and latitude spreads.
5. Compare time marginals to evaluate emergence timing.
6. Check the numerical intensity bound used for thinning.

**Important distinction:**

Calculate predicted counts and latitude moments from the fitted intensity integral rather than relying exclusively on simulated events.

This avoids introducing unnecessary sampling variability.

### Task 55 — Physical Interpretation

**Proposed approach:**

1. Extract the latitude ridge of the neural field at each time step.
2. Compare the neural ridge with the Week 03 belt and Week 04 champion.
3. Compare predicted ridges against observed emergence latitudes.
4. Calculate the latent-field envelope:

   \[
   E(s)=\int_0^{60}B(\lambda,s)\,d\lambda
   \]

5. Find the time at which the envelope peaks.
6. Compare peak time against the logarithm of each hemicycle's area-record amplitude.
7. Investigate whether stronger hemicycles reach their envelope peak earlier.

**Physical interpretation:**

An amplitude-dependent peak-time relationship may be consistent with aspects of the Waldmeier effect.

However, this does not establish that the neural field represents the Sun's true magnetic field.

---

## 3. Required Predictions — Pending

Before running the relevant Week 05 experiments, the learner must write four predictions with mechanisms.

1. **In-sample score:** Predict the sign of the neural model's training-score change and explain why.
2. **Held-out score:** Predict the sign of the held-out score change and explain why.
3. **Conditioning variant:** Predict which conditioning variant will perform best on held-out data and explain why.
4. **Epoch-selection leakage:** Estimate the gain in nats from selecting the best epoch using the scored wing.

**Status:** All four predictions remain pending.

**Tutor instruction:** Do not supply these predictions for the learner.

---

## 4. Recommended Starting Point for Next Session

Continue distinguishing a physically interesting learned field shape from a demonstrated predictive improvement.

### Unresolved Question

If the neural field and Week 04 champion both predict earlier envelope peaks for stronger hemicycles, but the neural field's relationship is steeper:

**How would paired held-out likelihood and timing measurements help determine whether that difference represents a genuine predictive improvement?**

---

## 5. Next-Session Instructions

1. Paste this HANDOFF after the Week 05 tutor prompt.
2. Resume from the current vocabulary levels.
3. Complete the four required predictions before running the corresponding experiments.
4. Continue working through Tasks 54 and 55.
5. Preserve the distinction between predictive accuracy, physical plausibility, and physical causation.

**Next vocabulary anchor:** Automatic differentiation

**Next physics anchor:** Waldmeier effect
