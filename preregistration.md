# Pre-registration: Faces in Thumbnails vs. Views-per-Day

> The analysis plan, fixed and publicly tagged (`v0-preregistration`) before any view data was queried. The tagged commit is the audit trail.
> Deviations after this point are allowed but logged in the Transparent Changes section at the bottom.

**Status:** DRAFT (becomes PRE-REGISTERED on the tagged commit)
**Design:** [design-spec.md](./design-spec.md)

## Prior exposure (stated honestly)

We have looked at faces in thumbnails before, on limited datasets and in a limited way, including some vision-model analysis. We do not know the answer to this study, and we have no read on the effect size; our loose prior, nothing more, is that faces probably matter less than the conventional wisdom claims. We pre-register the plan to stop ourselves from searching specifications after seeing the outcome, not to claim we approached the data blind. The real protection is the whole-channel holdout below (a number we have genuinely not seen), and the channels from that prior look are kept out of the holdout.

## Could the predictor be circular? (provenance check)

A predictor is circular only if the outcome (views) feeds back into how the predictor is computed for the same video. It does not here:

- **Face presence** and **face count** are read from the thumbnail image by a face detector. No view, watch-time, or engagement data is an input at any stage. There is no path from a video's views into its own face label.
- The **placebo** is a label permutation: the face flag shuffled among the videos within each channel's matched-in-time sets (see Primary analysis), not a content feature. It is a negative control, never a headline.

So this is content-derived measurement, not a circular score. The analogous risk for this kind of feature is not circularity but a biased detector, addressed by the detector-validation gate in the design spec.

## Hypotheses (directional)

- **H1 (primary, presence):** Within the same channel and the same time period, videos with a face in the thumbnail have higher views-per-day than videos without a face. Direction: positive.
- **H2 (primary, count):** Among videos that have a face, more faces relate to views-per-day in a non-decreasing way up to a small number of faces, then flat or declining (diminishing returns). This is registered as a *shape* hypothesis, not a high-vs-low contrast; we do not claim to know where any plateau or decline begins.
- **Exploratory (hypothesis-generating, not confirmatory):** how the presence effect varies by niche and by channel size; whether the placebo feature shows a comparable lift (a check on bundled-choice confounding, not a finding about the placebo).

## Primary analysis (specified exactly so the result is mechanically determined)

- **Unit:** the video. Videos are grouped by channel for every uncertainty calculation.
- **How confidence intervals are computed:** the lead method computes the face vs. no-face difference *within each qualifying channel*, then reports the median of those per-channel differences with a bootstrap interval that **resamples whole channels** (10,000 resamples, fixed seed, reported). A clustered-error regression (cluster-robust standard errors by channel) and a mixed-effects model (channel as a random effect) are reported as agreement cross-checks. The resampling unit is always the channel, never the video.
- **Predictor:** face present vs. absent, where "present" means the detector finds at least one face that clears BOTH (a) the detector confidence threshold (0.50, the gate's candidate floor) AND (b) a **size threshold T**: the face's bounding box is at least **T = 2.0%** of the thumbnail area. A face smaller than T does not count toward presence or count. T was fixed before any outcome query by a size-calibration pass (see Transparent Changes, 2026-06-13) that contains no view data. The headline is reported at the primary T = 2.0% and as a **sensitivity curve across T ∈ {0.5, 1.0, 2.0, 4.0}%**, so the result cannot hinge on the cutoff. (A change to the primary T is a logged deviation.)
- **Outcome:** views-per-day = a video's latest total views divided by days since publish.
- **How the outcome is compared (and the zero-view rule):** the primary comparison is **rank-based** (a per-channel median difference, the Hodges-Lehmann estimator, that depends only on the order of videos, so a single viral outlier cannot swing it). It needs no log and no arbitrary floor. Videos below a small view floor (candidate: fewer than 10 total views) are dropped, and the count dropped is reported separately for face and no-face videos, because an imbalance there is itself a finding. A log-scale version is reported only to show the headline is stable to the transform.
- **Same-period restriction via nearest-in-time matching (this is what makes it the primary design, not a bare within-channel comparison):** each face video is matched to the temporally nearest no-face video **of the same channel published within ±120 days**; the per-pair difference aggregates to a per-channel value, then across channels to the headline. We use nearest-in-time matching, not calendar-quarter buckets, to avoid an arbitrary grid where two videos a few weeks apart fall on opposite sides of a boundary and never compare. This holds era and channel phase roughly fixed and removes the age/timing trap (a channel's face and no-face videos clustering in different periods, either direction). The per-pair publish-date gap is reported (next item) so any residual time separation is visible.
- **Feasibility gate (fixed before the holdout is touched):** a channel contributes only if it has at least one face video with a no-face match inside the ±120-day window. Before any outcome number we count, on the holdout, how many channels contribute. **If fewer than 30 contribute, the window widens once to ±240 days** (the only fallback, locked here, not chosen after seeing the count); below 30 again, the result is reported inconclusive rather than forced. 30 is the floor for a stable channel-resampled bootstrap. (Structural context, metadata only: a typical qualifying channel publishes a median ~6 long-form videos per quarter, roughly one every ~16 days, so matches within ±120 days are structurally plausible; the gate confirms it.)
- **Headline number:** the median across qualifying channels of the within-channel, time-matched face-to-no-face views ratio, reported as a percent difference, with the channel-resampled interval.
- **Confounder handling:** the lead specification compares within channel and within time period, which absorbs channel size, niche, and era automatically. A pooled all-channels model that controls channel size, niche, video length, and publish year explicitly is reported as a deliberately more-confounded point of comparison. We do **not** control click-through rate (a mediator, on the path) or recommendation-shelf placement (a collider).
- **Shape test for count:** each count bin vs. the one-face reference, plus a formal monotone-trend test (Jonckheere-Terpstra), plus a smoothed (LOESS) curve of views against count among face videos as a visual.

## Secondary / exploratory analyses

- **Count curve:** among face videos only, bins 1 / 2 / 3 / 4+, collapsing the top bin upward until each remaining bin holds enough distinct channels (candidate: at least 30) and enough videos (candidate: at least 200). Absolute median views-per-day per bin with a channel-resampled interval, each vs. the one-face reference. The primary count comparison holds *content format* constant, because count tracks format (podcasts, panels) far more strongly than presence does.
- **Placebo / negative control:** shuffle the face flag among the videos *within each channel's matched-in-time sets* (preserving the local face rate, breaking the video-to-flag link) and run the identical pipeline. A non-zero lift means the pipeline manufactures an effect from the matching structure itself; faces clearly beating this shuffled baseline is the real test. It tests only the matching structure, not the topic confound: the shuffle breaks the face/topic link the "it's just topic" critique relies on. Topic is addressed only partially (by the time-matched design and the within-format run) and stays a stated residual confounder. (A content placebo like thumbnail color is rejected: color plausibly affects clicks, so it is not outcome-inert.)
- **Per-niche effect:** the spread of the presence effect across niches (median and range). Exploratory.
- **Multiple-comparisons control:** the two primary tests (presence, count shape) are confirmatory. Every other comparison (per-niche, per-size, each robustness fork) is exploratory and corrected for false-discovery rate at q = 0.10 across that family. We keep a lab-wide registry of every analysis run.

## Outlier handling (decided in advance)

The rank-based primary comparison is inherently robust to viral outliers (nothing is discarded; rank limits their leverage). We report all three legs of the standard outlier check, log-scale, rank/robust, and winsorized at the 99th percentile, and require them to agree in sign and rough size. Viral videos are signal, not noise, and are never dropped on outlier grounds; the only rows removed are the sub-floor view drops and the duration/Shorts exclusions, both counted.

## Practical-significance thresholds (declared now)

- **Presence decision rule:** (a) the channel-resampled 95% interval must exclude 0 (the effect is real), AND (b) the point estimate must reach **+10% median views-per-day** (it is meaningful). At our sample size (a) is near-automatic, so (b) is the operative bar. "Present but trivial" = real but under +10%. **"Inconclusive"** = the interval is wide enough that +10% falls inside it (a power failure, reported as inconclusive, never as a null or as "put a face on it" support). If the feasibility gate's contributing-channel count stays under 30 even at the ±240-day fallback, the result is inconclusive, not trivial.
- **Count:** each additional-face step must move the median by at least **5%**, with its interval clear of zero, to count as a real step. Otherwise the curve is reported as flat past presence.

## Locked holdout

- **The slice:** a fixed ~20% of qualifying channels, chosen by a deterministic function of the channel so the selection is reproducible and was set before any exploration. We report the holdout's video-count and niche distribution but do not re-draw it to balance; the deterministic rule is the only selection. All exploratory work, detector tuning, and threshold selection happen on the other 80%.
- **Previously-looked-at channels are excluded** from the holdout and forced onto the exploration side, encoded before the selection rule is applied.
- **Committed:** at the `v0-preregistration` tag, before any outcome exploration.
- The headline number comes from this holdout, with a channel-resampled interval, not a bare point estimate.
- **How the within-channel headline is read off held-out channels:** a within-channel comparison only exists for channels in the fit, so we **re-run the within-channel, time-matched comparison inside the holdout channels** and report that as the headline (with its channel-resampled interval). The exploration-set result is the confirming companion; the pooled comparison is reported separately as the more-confounded number.

## Statistical stance (scale-aware)

At our scale, statistical significance is meaningless (any non-zero effect is "significant"), so we de-emphasize p-values and report effect sizes, confidence intervals that account for channels not being independent, and the practical-significance thresholds above. Every relationship is correlational; the data is observational and nothing was randomized. The headline describes only channels that *mix* face and no-face thumbnails; it does not generalize to always-face or never-face channels, and that mix/always/never split is reported.

**Why views-per-day is the outcome, not click-through.** Views-per-day is what creators care about; click-through matters only insofar as it drives views. So a face lifting clicks without moving views-per-day is a finding, not a metric limitation. We claim only that the click advantage did not survive to views *in our data*, not that faces affect nothing but clicks, since views-per-day is downstream of the platform's distribution, which we can't observe.

## Planned robustness checks

- [ ] Headline holds under alternative minimum-age cutoffs (30 / 90 / 180 days).
- [ ] Headline holds when the largest 1% of channels are excluded.
- [ ] Subgroup check: same direction within each major niche and channel-size band (holds in at least 3 of 4 size tiers); a majority-of-tiers direction flip is reported and explained, not suppressed.
- [ ] Holdout replicates the exploration-set result.
- [ ] Pooled vs. confounder-adjusted vs. within-channel results compared side by side.
- [ ] Three analyses (log / rank-robust / winsorized) agree.
- [ ] Intervals from the three uncertainty methods (per-channel-aggregate, clustered-error, mixed-effects) agree.
- [ ] Feasibility gate: ≥ 30 holdout channels have a face video with a no-face match within ±120 days; else the ±240-day fallback applies, else inconclusive.
- [ ] The shuffled-label placebo shows a materially smaller lift than faces.
- [ ] Time-matching on vs. off; the per-pair publish-date gap is reported; the headline survives the restriction.
- [ ] Detector-validation gate passed (overall recall above floor, miss rate not trending across the views range, misses not piled in one hard style at one end) before any of the above.
- [ ] Headline holds when reported separately for short (≤ ~3 min) vs. longer videos (the long-form filter change of 2026-06-12; see Transparent Changes).

## What has to be true to publish

The headline is publishable as a positive finding only if it holds under at least two alternative specifications and within major subgroups, the holdout re-run meets the presence decision rule above (interval excludes 0, point estimate ≥ +10%), the feasibility gate passed (otherwise the result is inconclusive, not a finding), faces clearly beat the shuffled-label placebo, and the detector gate passed. A result that flips under reasonable alternatives, fails to beat the placebo, or comes back inconclusive is reported as such, not dressed up as a null or a finding.

---

## Transparent Changes (post-registration deviations)

> A pre-registration is a plan, not a prison. Every change after the tag is logged here with date and reason. An empty section means none.

- **2026-06-12, corrected how the long-form filter is computed (the cohort definition is unchanged).** The cohort was always "long-form, organic, public videos." We had operationalized "long-form" with two stacked rules: a long-form content-type label *and* a duration floor (over ~3 minutes). The floor was a redundant backstop, and it was over-excluding: the content-type label already separates long-form from Shorts on short videos by thumbnail orientation (horizontal counts as long-form), so the duration floor was discarding short horizontal long-form videos that already met the intended criterion. We removed the floor and rely on the content-type label alone, recovering those videos. The intended population is the same; we stopped under-counting it. We add a robustness check reporting the within-channel effect separately for short (≤ ~3 min) and longer videos; the headline must hold in both. That split also surfaces the one risk this introduces: the orientation classifier (not a hard duration gate) now decides which short videos qualify, so if its errors correlated with both face presence and views, the two partitions would diverge.

- **2026-06-13, operationalized "a face" with a size threshold (the design intent is unchanged; this fills a gap the registration left open).** The plan said "face present" without defining how big a detection must be to count. Hand-labeling a validation sample showed this is the crux: tiny background faces and faces inside pictured photos/montage tiles are ambiguous, and a bare "detector found something" binary is unstable. We resolved it objectively: a face counts iff its bounding box is at least **T = 2.0%** of the thumbnail area (in addition to the 0.50 detector-confidence floor). T was chosen from a size-calibration pass (a human marked 552 detected faces as "counts / doesn't" purely on appearance at their rendered size, **with no view data in front of them**), so T cannot be a garden-of-forking-paths choice on the outcome. The keep-rate crossed 50% near 1.0% area and was solid (~93%+) by 2.0%; we set the primary T at the solid-keep floor (2.0%) and report the headline as a **sensitivity curve across T ∈ {0.5, 1.0, 2.0, 4.0}%** so the finding must hold across the cutoff, not at one point. Bounding-box areas are captured at detection time, so the curve costs no re-detection. This also changes "count" to mean "faces clearing T," which makes count more meaningful (it no longer inflates on montage thumbnails full of tiny faces) and is still treated as the format-confounded secondary it always was.

- **2026-06-13, the contrast is reported on age-controlled `log(views)`, not raw views-per-day (same model, artifact moved out of the outcome).** The plan pre-registered views-per-day (VPD = views / age) as the outcome. After freezing we found the cohort sits on a single measurement clock: 99.4% of videos had their view count captured across two days (2026-06-12/13). Age is therefore *when we measured*, not a property of the video, yet VPD puts it in the denominator. The within-channel nearest-in-time matcher did not remove it (matched pairs still span a median ~15-day publish-gap, which is an age-gap that leaks into VPD), and restricting to near-simultaneous pairs "fixes" it only by silently dropping ~38% of pairs (a non-random, higher-cadence subset). The honest estimator keeps every video and removes age explicitly: a channel-fixed-effects regression of `log(views)` on the face flag plus `log(age)`. This is algebraically the *same model* as an age-controlled `log(VPD)` regression (switching the outcome from VPD to views only shifts the age coefficient by exactly 1, leaving the face coefficient identical), so it is a reframing that takes the measurement artifact out of the outcome, not a new specification chosen after seeing results. We report it at the primary T = 2.0% with a whole-channel bootstrap interval, on the sealed holdout, and show the naive (no-age-control) and tight-age-matched-pair versions alongside it. The directional hypothesis and the within-channel, mix-channels-only estimand are unchanged.

  - **Cartoon/illustrated faces are counted as faces (verified, not excluded).** "A face" is operationally whatever the detector finds; we confirmed by inspecting the detector's bounding boxes that the face-detection model reliably fires on illustrated/cartoon/drawn faces, not only photographic ones. We do not attempt to separate illustrated from photographic faces: that distinction is not in the detector's output and a human pass over ~2M videos is infeasible, so the metric is "face-like object the detector recognizes," photographic or not. Readers should read every "face" result as "face-like object on the thumbnail," not "photographed human." This is a property of the detector, applied identically to all videos, so it cannot bias the within-channel comparison.
