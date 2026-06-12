# Pre-registration: Faces in Thumbnails vs. Views-per-Day

> The analysis plan, fixed and publicly tagged (`v0-preregistration`) before any view data was queried. The tagged commit is the audit trail.
> Deviations after this point are allowed but logged in the Transparent Changes section at the bottom.

**Status:** PRE-REGISTERED (tagged v0-preregistration, 2026-06-12)
**Design:** [design-spec.md](./design-spec.md)

## Prior exposure (stated honestly)

We have looked at faces in thumbnails before, on limited datasets and in a limited way, including some vision-model analysis. We do not know the answer to this study, and we have no read on the effect size; our loose prior, nothing more, is that faces probably matter less than the conventional wisdom claims. We pre-register the plan to stop ourselves from searching specifications after seeing the outcome, not to claim we approached the data blind. The real protection is the whole-channel holdout below (a number we have genuinely not seen), and the channels from that prior look are kept out of the holdout.

## Could the predictor be circular? (provenance check)

A predictor is circular only if the outcome (views) feeds back into how the predictor is computed for the same video. It does not here:

- **Face presence** and **face count** are read from the thumbnail image by a face detector. No view, watch-time, or engagement data is an input at any stage. There is no path from a video's views into its own face label.
- The **placebo feature** (a thumbnail property with no plausible link to views, e.g. "mostly blue") is likewise read from pixels only, and is used as a negative control, never as a headline.

So this is content-derived measurement, not a circular score. The analogous risk for this kind of feature is not circularity but a biased detector, addressed by the detector-validation gate in the design spec.

## Hypotheses (directional)

- **H1 (primary, presence):** Within the same channel and the same time period, videos with a face in the thumbnail have higher views-per-day than videos without a face. Direction: positive.
- **H2 (primary, count):** Among videos that have a face, more faces relate to views-per-day in a non-decreasing way up to a small number of faces, then flat or declining (diminishing returns). This is registered as a *shape* hypothesis, not a high-vs-low contrast; we do not claim to know where any plateau or decline begins.
- **Exploratory (hypothesis-generating, not confirmatory):** how the presence effect varies by niche and by channel size; whether the placebo feature shows a comparable lift (a check on bundled-choice confounding, not a finding about the placebo).

## Primary analysis (specified exactly so the result is mechanically determined)

- **Unit:** the video. Videos are grouped by channel for every uncertainty calculation.
- **How confidence intervals are computed:** the lead method computes the face vs. no-face difference *within each qualifying channel*, then reports the median of those per-channel differences with a bootstrap interval that **resamples whole channels** (10,000 resamples, fixed seed, reported). A clustered-error regression (cluster-robust standard errors by channel) and a mixed-effects model (channel as a random effect) are reported as agreement cross-checks. The resampling unit is always the channel, never the video.
- **Predictor:** face present vs. absent, where "present" means the detector finds at least one face at or above a confidence threshold fixed by the detector-validation gate before any outcome query. (The chosen threshold is recorded here; a change is a logged deviation.)
- **Outcome:** views-per-day = a video's latest total views divided by days since publish.
- **How the outcome is compared (and the zero-view rule):** the primary comparison is **rank-based** (a per-channel median difference, the Hodges-Lehmann estimator, that depends only on the order of videos, so a single viral outlier cannot swing it). It needs no log and no arbitrary floor. Videos below a small view floor (candidate: fewer than 10 total views) are dropped, and the count dropped is reported separately for face and no-face videos, because an imbalance there is itself a finding. A log-scale version is reported only to show the headline is stable to the transform.
- **Same-period restriction (this is what makes it the primary design, not a bare within-channel comparison):** face and no-face videos are compared **within the same channel and the same publish-quarter**. Operationally, the difference is computed inside each channel-and-quarter cell that has at least one video on each side, then those cells aggregate to a per-channel value, then channels aggregate to the headline. This holds the era and the channel's phase roughly fixed. It removes a specific trap: because views-per-day divides by age, if a channel's face videos happen to cluster in a different time period than its no-face videos (in either direction, we assume nothing about which), that timing gap would otherwise leak into the comparison. We also measure it directly (next item).
- **Headline number:** the median across qualifying channels of the within-channel, same-period face-to-no-face views ratio, reported as a percent difference, with the channel-resampled interval.
- **Confounder handling:** the lead specification compares within channel and within time period, which absorbs channel size, niche, and era automatically. A pooled all-channels model that controls channel size, niche, video length, and publish year explicitly is reported as a deliberately more-confounded point of comparison. We do **not** control click-through rate (a mediator, on the path) or recommendation-shelf placement (a collider).
- **Shape test for count:** each count bin vs. the one-face reference, plus a formal monotone-trend test (Jonckheere-Terpstra), plus a smoothed (LOESS) curve of views against count among face videos as a visual.

## Secondary / exploratory analyses

- **Count curve:** among face videos only, bins 1 / 2 / 3 / 4+, collapsing the top bin upward until each remaining bin holds enough distinct channels (candidate: at least 30) and enough videos (candidate: at least 200). Absolute median views-per-day per bin with a channel-resampled interval, each vs. the one-face reference. The primary count comparison holds *content format* constant, because count tracks format (podcasts, panels) far more strongly than presence does.
- **Placebo / negative control:** the identical within-channel, same-period pipeline run on the placebo feature. If the placebo lift is about the same as the face lift, the face result is consistent with bundled-choice confounding and we say so; if faces clearly beat the placebo, that critique weakens.
- **Per-niche effect:** the spread of the presence effect across niches (median and range). Exploratory.
- **Multiple-comparisons control:** the two primary tests (presence, count shape) are confirmatory. Every other comparison (per-niche, per-size, each robustness fork) is exploratory and corrected for false-discovery rate at q = 0.10 across that family. We keep a lab-wide registry of every analysis run.

## Outlier handling (decided in advance)

The rank-based primary comparison is inherently robust to viral outliers (nothing is discarded; rank limits their leverage). For the log-scale and pooled robustness versions we additionally report three analyses, log-scale, rank/robust, and winsorized at the 99th percentile, and require them to agree in sign and rough size. Viral videos are signal, not noise, and are never dropped on outlier grounds; the only rows removed are the sub-floor view drops and the duration/Shorts exclusions, both counted.

## Practical-significance thresholds (declared now)

- **Presence:** the within-channel, same-period effect must clear **+10% median views-per-day** to be called meaningful. Below +10% (or any negative estimate) it is reported as "present but trivial" or "no meaningful association," never as support for "put a face on it."
- **Count:** each additional-face step must move the median by at least **5%**, with its interval clear of zero, to count as a real step. Otherwise the curve is reported as flat past presence.

## Locked holdout

- **The slice:** a fixed ~20% of qualifying channels, chosen by a deterministic function of the channel so the selection is reproducible and was set before any exploration. We report the holdout's video-count and niche distribution but do not re-draw it to balance; the deterministic rule is the only selection. All exploratory work, detector tuning, and threshold selection happen on the other 80%.
- **Previously-looked-at channels are excluded** from the holdout and forced onto the exploration side, encoded before the selection rule is applied.
- **Committed:** at the `v0-preregistration` tag, before any outcome exploration.
- The headline number comes from this holdout, with a channel-resampled interval, not a bare point estimate.
- **How the within-channel headline is read off held-out channels:** a within-channel comparison only exists for channels in the fit, so we **re-run the within-channel, same-period comparison inside the holdout channels** and report that as the headline (with its channel-resampled interval). The exploration-set result is the confirming companion; the pooled comparison is reported separately as the more-confounded number.

## Statistical stance (scale-aware)

At our scale, statistical significance is meaningless (any non-zero effect is "significant"), so we de-emphasize p-values and report effect sizes, confidence intervals that account for channels not being independent, and the practical-significance thresholds above. Every relationship is correlational; the data is observational and nothing was randomized. The headline describes only channels that *mix* face and no-face thumbnails; it does not generalize to always-face or never-face channels, and that mix/always/never split is reported.

## Planned robustness checks

- [ ] Headline holds under alternative minimum-age cutoffs (30 / 90 / 180 days).
- [ ] Headline holds when the largest 1% of channels are excluded.
- [ ] Subgroup check: same direction within each major niche and channel-size band (holds in at least 3 of 4 size tiers).
- [ ] Holdout replicates the exploration-set result.
- [ ] Pooled vs. confounder-adjusted vs. within-channel results compared side by side.
- [ ] Three analyses (log / rank-robust / winsorized) agree.
- [ ] Intervals from the three uncertainty methods (per-channel-aggregate, clustered-error, mixed-effects) agree.
- [ ] The placebo feature shows a materially smaller lift than faces.
- [ ] Same-period restriction on vs. off; the face/no-face publish-date gap is reported; the headline survives the restriction.
- [ ] Detector-validation gate passed (overall recall above floor, miss rate not trending across the views range, misses not piled in one hard style at one end) before any of the above.

## What has to be true to publish

The headline is publishable only if it holds under at least two alternative specifications and within major subgroups, the holdout re-run clears the +10% threshold with an interval excluding it, the placebo lift is materially smaller, and the detector gate passed. A finding that flips under reasonable alternatives or fails to beat the placebo is demoted to exploratory or cut.

---

## Transparent Changes (post-registration deviations)

> A pre-registration is a plan, not a prison. Every change after the tag is logged here with date and reason. An empty section means none.

- (none yet)
