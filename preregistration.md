# Pre-registration, Faces in Thumbnails vs. Views-per-Day

> Phase 2 deliverable and the rigor keystone.
> **Committed (and tagged `v0-preregistration` in the public replication repo) BEFORE running any outcome analysis.** The tagged commit is the audit trail.
> Once committed, deviations are allowed but must be logged in the Transparent Changes section.

**Status:** PRE-REGISTERED (tagged v0-preregistration, 2026-06-12)
**Design spec:** [design-spec.md](./design-spec.md)

## Prior exposure (honesty about pre-existing data)

We are not blind, and we say so plainly:

- **Have we seen any version of this relationship before?** Partially. An internal research phase (Feb to Jun 2026) ran InsightFace SCRFD on **three channels** (Dan Martell, Alex Hormozi, Tenicor) and computed per-channel face→VPD Spearman ρ of +0.046 to +0.340 (`research/data/thumbnail_faces.tsv`, `face_vpd_correlations.tsv`). We have seen a weak-to-moderate positive signal on three business-niche channels. We have NOT seen any cross-channel aggregate, any within-channel same-period contrast, the count curve, or anything on the holdout.
- **What priors do we hold on direction/magnitude?** We expect a positive but modest within-channel association for face *presence* (folklore is strong; our 3-channel peek was positive but variable). We hold weaker priors on the *count* curve and genuinely do not know its shape.
- This pre-registration fixes the analysis spec to prevent specification-searching. It does **not** claim analyst blindness. The real protection is the channel-level holdout (below), reported in the methodology, and the exclusion of the three previously-seen channels from that holdout.

## Feature-provenance & leakage audit

Leakage = a function of the outcome enters the score's computation for the *same observation*.

| Predictor | Built from (data path) | Outcome signal in the score for the same item? | Was the feature SELECTED by VPD fit? | Predictive claim allowed? |
|---|---|---|---|---|
| `has_face` (binary) | InsightFace SCRFD reads the thumbnail image pixels; outputs face bounding boxes. No view/VPD/engagement data is an input at any point. | **No.** No outcome path exists for any video. | No. | **Yes.** Untrained, content-derived feature. Not circular. |
| `n_faces` (count) | Same detector, count of boxes above the confidence threshold. | **No.** | No. | **Yes.** |
| placebo feature (e.g. dominant-color-is-blue) | Pixel statistics of the thumbnail. | **No.** | No. | Negative control only (no headline). |

**Scope:** faces is a **global feature** (one relationship across all channels, not a per-channel-calibrated score). Per the audit rule, the holdout is therefore **whole channels** (not within-channel-video, which is the avatar-relevance case). Leakage is not a concern here; the analog risk is detector bias, handled by the detector-validation gate in the design spec (VPD-decile-stratified recall; gate on recall-not-trending-with-VPD).

## Hypotheses (directional)

- **H1 (primary):** Within the same channel and the same time period, videos with a face in the thumbnail have higher views-per-day than videos without a face. Direction: positive.
- **H2 (primary, count):** Among videos that have a face, the within-channel relationship between face *count* and views-per-day is non-decreasing up to a small number of faces, then flat or declining (diminishing returns). We pre-register this as a *shape* hypothesis, not a top-vs-bottom contrast; we do not claim to know where the plateau or decline begins.
- **Exploratory (hypothesis-generating, NOT confirmatory):** per-niche heterogeneity of the H1 effect; subscriber-band heterogeneity; whether the placebo feature shows a comparable lift (a diagnostic of bundled-choices confounding, not a finding about the placebo).

## Primary analysis

**This is the test the headline rests on. Specified exactly so the result is mechanically determined.**

- **Unit of analysis:** video.
- **Clustering:** videos clustered by channel. The primary CI is computed by **per-channel-then-aggregate**: compute the within-channel face/no-face VPD contrast per qualifying channel, then report the median across channels with a **bootstrap CI that resamples channels** (10,000 resamples, seed = 20260612, reported). Cluster-robust SEs (`cov_type='cluster'`, `groups=channel_id`) and a MixedLM (channel random intercept) are reported as concordance cross-checks. The resampling unit is always the channel, never the video.
- **Predictor:** `has_face` ∈ {0, 1}, defined as ≥ 1 SCRFD face box at confidence ≥ the threshold fixed by the detector-validation gate (candidate 0.50; final value locked by the gate before any outcome query and recorded here as a Transparent Change if it differs).
- **Outcome:** views-per-day = latest `youtube.VideoSnapshot.total_views` / days since `published_at`.
- **VPD transform + zero-handling:** the **primary contrast is rank-based in linear VPD space** (Hodges-Lehmann median-difference / median-ratio per channel), which is undefined-free and needs no log floor. Zero/low-view rule: drop videos with `total_views` < 10, and **report the count of drops split by `has_face`** (asymmetry is itself reported). Secondary form: `log10(views + 1)`-derived VPD, reported only to show the headline is stable to the transform.
- **Same-period restriction (this is what makes it the primary spec, not bare FE):** the within-channel contrast compares face vs. no-face videos **within publish-quarter buckets nested in channel**. Operationally: include channel×publish-quarter as the fixed-effect stratum, or (equivalently for the aggregate) compute the contrast within each channel×quarter cell that contains ≥ 1 video on each side, then aggregate cells to a channel value, then channels to the headline. This holds era/algorithm-regime roughly fixed and defuses the VPD-age × face-trend confound.
- **Headline computation:** the median across qualifying channels of the within-channel, same-period median VPD ratio (face ÷ no-face), reported as a percent difference `(ratio − 1) × 100`, with the channel-bootstrap CI.
- **Confounder-adjusted model (confounders only, per the DAG):** `VPD ~ has_face` with **channel fixed effects** and **publish-quarter fixed effects** as the lead spec. A pooled cross-channel model `log10(VPD+1) ~ has_face + log(subscribers) + niche + log(duration) + publish_year` is reported as the explicitly-more-confounded robustness comparison. We do **not** control CTR (mediator) or recommendation-shelf placement (collider).
- **Non-linearity check:** for the H2 count curve, report each bin vs. the 1-face reference plus a Jonckheere-Terpstra monotone-trend test (the ordinal-predictor trend test); LOESS of VPD on count among face videos as a visual.

## Secondary / exploratory analyses

- **H2 count curve:** among face videos only, bins `{1, 2, 3, 4+}`, collapsing the top bin upward until each retained bin holds ≥ 30 distinct channels AND ≥ 200 videos. Absolute median VPD per bin with a channel-bootstrap CI, each vs. the 1-face reference. **Primary count spec is within (channel × format)** using `format_label`, because count proxies format (podcasts/panels) far more strongly than presence does.
- **Placebo / negative control:** the identical within-channel same-period pipeline on the placebo feature. Reported as a diagnostic: if the placebo lift ≈ the face lift, the face result is consistent with bundled-choices confounding and we say so; if faces clearly exceed the placebo, the confound critique weakens.
- **Per-niche heterogeneity:** distribution of the H1 within-channel effect across niches (median + IQR). Exploratory.
- **Multiple-comparisons control:** the two primary tests (H1 presence, H2 count shape) are confirmatory and FDR-exempt. **Every** other contrast (per-niche, subscriber-band, each robustness/sensitivity fork) is exploratory and carries **Benjamini-Hochberg FDR at q = 0.10** over the family of subgroup tests. The lab-wide test registry records every spec run (file-drawer defense).

## Outlier handling (decided in advance)

The rank-based primary contrast is inherently robust to viral outliers (no value is discarded; rank caps their leverage). For the log-space secondary and the pooled robustness model, additionally apply the house **Three-Analysis Rule**: report (a) log10 analysis, (b) rank/robust analysis, (c) VPD winsorized at the 99th percentile, and require they converge in sign and rough magnitude. Viral videos are signal, not noise; none are dropped on outlier grounds (only the < 10-view floor and the Shorts/duration floor remove rows, both counted).

## Practical-significance threshold (declared now)

- **H1 presence:** the within-channel same-period median VPD lift must exceed **+10%** to be called a meaningful, headline-worthy effect. Below +10% (or any negative point estimate) we report it as "present but trivial" or "no meaningful association," not as support for "put a face on it."
- **H2 count:** each additional-face step must move median VPD by **≥ 5%** (and clear its bin's bootstrap CI of zero) to be called a real step. Otherwise the curve is reported as flat past presence.

## Locked holdout

- **Holdout slice (by channel):** 20% of qualifying channels selected by a deterministic hash, `sha1(channel_id) mod 5 == 0`, **stratified post-hoc only for reporting** (we report the holdout's video-count and niche distribution but do not re-draw to balance it; the hash is the sole selection rule, locked here). All EDA, detector tuning, threshold selection, and robustness exploration happen on the other 80%.
- **Prior-exposure exclusion:** the three previously-seen channels (Dan Martell, Alex Hormozi, Tenicor) are forced onto the exploration side and may never enter the holdout, encoded as an explicit exclusion before the hash is applied.
- **Committed:** the `v0-preregistration` tag, before any outcome exploration.
- The published headline number comes from this holdout, reported **with a channel-clustered CI**, not a bare point estimate.
- **Within-channel FE + holdout reconciliation:** a fixed-effects coefficient only exists for channels in the fit, so we cannot read an FE headline off held-out channels indirectly. **Choice (a): we REFIT the within-channel same-period model inside the holdout channels** and report that coefficient (and its channel-bootstrap CI) as the headline. The exploration-set FE result is the confirmatory robustness companion; the pooled/between contrast is reported separately as the explicitly-more-confounded number. (Option (b) partial-pooling and (c) pooled-headline are reported as additional robustness, not the headline.)

## Statistical stance (N-aware)

With N in the millions, we de-emphasize p-values (near-zero for any non-zero effect) and report effect sizes, confidence intervals computed with channel clustering (videos within a channel are not independent; naive videos-as-independent CIs are a fiction, design effect ~15), and the practical-significance thresholds above. Every relationship is correlational; the data is observational and nothing was randomized. The headline is explicitly a **switcher** effect (channels that vary `has_face`); it does not generalize to always-face or never-face channels, and the switcher/always/never split is reported.

## Planned robustness checks (Phase 3)

- [ ] Re-run headline under alternative min-age thresholds (30 / 90 / 180 days).
- [ ] Re-run excluding the top 1% of channels by subscriber count.
- [ ] Subgroup / Simpson's check: re-run within each major niche and subscriber band (direction holds in ≥ 3 of 4 channel-size tiers).
- [ ] Channel-split holdout: headline replicates on the locked holdout (the refit-inside-holdout coefficient).
- [ ] Simple (pooled) vs. confounder-adjusted vs. within-channel fixed-effects effect compared side by side.
- [ ] Three-Analysis Rule (log / rank-robust / winsorized) converges.
- [ ] CIs recomputed with channel clustering, not videos-as-independent; per-channel-aggregate, cluster-robust, and MixedLM concord.
- [ ] Placebo feature shows materially smaller lift than faces.
- [ ] Same-period restriction on vs. off: the face/no-face publish-date gap diagnostic is reported; headline survives the restriction.
- [ ] Detector-validation gate passed (marginal recall ≥ floor AND recall does not trend with VPD decile AND misses don't concentrate in a VPD-tail hard-style) before any of the above.

## Validation thresholds to publish

The headline is publishable only if it **holds under ≥ 2 alternative specifications AND within major subgroups**, the holdout refit clears the **+10%** practical-significance threshold with a CI excluding it, the placebo lift is materially smaller, and the detector gate passed. A finding that flips under reasonable alternatives or fails to beat the placebo is demoted to exploratory or cut.

---

## Transparent Changes (post-registration deviations)

> A preregistration is a plan, not a prison. Log every deviation here with date and reason. An empty section means none.

- (none yet)
