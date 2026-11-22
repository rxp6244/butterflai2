HANDOFF
turns: 15
learns by: example-in-context

domain: point processes | level: 4 | milestone: none | anchor: likelihood decomposition
marginal intensity | claim: no | prior: correct | end: deployed | "the KS statistic only evaluates timing through the marginal intensity."
other deployed: point-process likelihood, intensity integral, integral normalization, peak normalization, conditional-latitude density, time-rescaling, temporal KS, event counts
other open: thinning, posterior predictive check, model-based simulation check, residual analysis

domain: statistical inference | level: 4 | milestone: none | anchor: likelihood decomposition
ablation | claim: yes | prior: correct | end: deployed | "The strongest individual ablation was amplitude-dependent width"
leaderboard | claim: yes | prior: correct | end: deployed | "the development leaderboard is provisional because the candidate was selected using the same folds."
generalization | claim: yes | prior: correct | end: deployed | "If only a few hemicycles improved, I would be less confident that the gain generalizes."
overfitting | claim: yes | prior: correct | end: deployed | "The selected model may have some overfitting to the development comparisons"
metric gaming | claim: yes | prior: correct | end: deployed | "Ranking it against the honest models would be metric gaming."
model selection | claim: yes | prior: none | end: deployed | "Model selection can make the development leaderboard optimistic because I chose the best candidate using the same folds that were used to evaluate it."
other deployed: held-out likelihood, negative log-likelihood, paired gain, standard error, paired comparison, replication unit, identifiability, nested model, shape parameter, directional hypothesis, controlled ablation, candidate model, model-selection bias, parameter interaction, non-additive effect, information leakage, conditional bound, likelihood decomposition
other open: paired standard error, parameter stability, independent evaluation

domain: solar cycle physics | level: 4 | milestone: none | anchor: hemispheric asymmetry
hemispheric asymmetry | claim: no | prior: none | end: deployed | "whether hemispheric asymmetry justifies separate parameters."
other deployed: hemicycle, latitude profile, belt width, amplitude-dependent width, latent magnetic belt, threshold-emission model, super-Gaussian latitude profile, Gaussian baseline, latitude centroid, latitude spread, physical plausibility
other open: latent field, emission mechanism, physical causation, hemispheric parameter pooling

## Week 04 Original Knob

**Name:** Super-Gaussian latitude profile

**Research question:** Does a flatter central magnetic belt with sharper edges predict sunspot emergence latitude better than the Gaussian baseline?

**Parameterization:**

P(Δλ, w, q) = exp[-0.5(|Δλ|/w)^q]

- q = 2 exactly recovers the Gaussian baseline.
- q > 2 produces a flatter center and sharper edges.

**Directional hypothesis:** The super-Gaussian profile should produce a positive paired held-out likelihood gain relative to the Gaussian baseline.

**Development result:**
- Mean paired gain: +0.1234 nats per hemicycle-year
- Paired standard error: 0.0466
- Improved hemicycles: 14 of 18

The result supports the predicted direction under the development protocol but does not establish that the underlying magnetic belt is physically super-Gaussian.

## Main Experimental Findings

The strongest individual ablation was amplitude-dependent width, with a mean paired gain of +0.6880 nats per hemicycle-year and a standard error of 0.2926. It improved 16 of 18 hemicycles.

The combined candidate included amplitude-dependent width, a two-sided time profile, and the super-Gaussian latitude profile.

Its mean paired held-out gain was +0.8990 nats per hemicycle-year, with a standard error of 0.4182. It improved 14 of 18 hemicycles.

The combined gain was smaller than the sum of the individual gains, suggesting non-additive effects. This does not establish which parameter interactions caused the difference.

The development leaderboard remains provisional because the models were selected using the same development folds.

The learner demonstrated understanding that the two-dimensional likelihood evaluates counts, times, and latitudes, while the time-rescaling KS statistic evaluates timing through the marginal intensity.

The per-wing rise parameter's apparent +3.0340 gain is a conditional bound rather than an honest held-out prediction because the held-out hemicycle contributed its own fitted shape parameter.

Synthetic butterfly simulations showed improvements in latitude centroid and spread relative to the baseline, but remaining discrepancies prevent strong physical conclusions.

## Next Learning Priorities

1. Apply likelihood decomposition to distinguish temporal and conditional-latitude contributions to the combined model's gain.
2. Examine identifiability and stability of the super-Gaussian shape parameter across development folds.
3. Compare amplitude-only, latitude-only, and combined-width models using controlled comparisons.
4. Investigate hemispheric asymmetry and whether separate parameters are justified.
5. Preserve the fixed observation window, quadrature mesh, latitude domain, and held-out information rules when comparing models.

**Next-session anchor:** likelihood decomposition.

The learner has used likelihood decomposition correctly to formulate a follow-up question but has not yet demonstrated the calculation or interpreted the separate likelihood contributions.

The next session should focus on determining whether the combined model's improvement comes primarily from temporal prediction or conditional-latitude prediction.
