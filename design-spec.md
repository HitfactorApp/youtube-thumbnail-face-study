# Design Spec: Faces in Thumbnails vs. Views-per-Day

> Written before the pre-registration and before any query touching views. The face signal must be built, so this spec also locks a detector-validation gate that runs first.

## The question

Within a channel, do videos with a human face in the thumbnail get more views-per-day than videos without, and does the number of faces matter? "Put a face on it" is constant thumbnail advice and rarely measured at scale with the channel difference removed.

**Prior exposure:** we have looked at this before, on limited data, including some vision-model analysis. We do not know the answer or the effect size; our loose prior is that faces matter less than the advice claims. The protection is the locked whole-channel holdout below, and the channels from that prior look are excluded from it.

## 1. Observational, not experimental

Every finding is correlational. A face is a creator's choice; we observe it, we randomize nothing. The within-channel design strengthens the association but does not make it causal (a creator adding a face may change topic, era, or effort at the same time, see §5).

## 2. Unit and clustering

**The row is the video** (the claim is about a per-video choice). The channel is the cluster, not the unit; aggregating to the channel invites Simpson's paradox.

**Videos in the same channel are not independent** (shared creator, audience, niche, cadence), so treating them as independent makes intervals too narrow: correlated observations carry less information than their count implies, and the gap widens with both cluster size and intra-channel correlation. Every interval therefore uses the channel as the resampling unit: the lead method computes the effect within each channel and summarizes across channels (median + a bootstrap that resamples whole channels), with a clustered-error model and a mixed-effects model as cross-checks.

**The headline is within-channel.** Comparing face vs. no-face videos inside the same channel cancels every stable channel trait (size, niche, audience, production quality), so it can't be dismissed as "big channels just use faces more." The pooled comparison is reported only as a more-confounded contrast.

**Who the number describes.** A within-channel comparison only exists for channels using *both* styles; always-face and never-face channels drop out. So the effect describes channels that mix both, not all creators, and a faceless channel deciding whether to start contributes nothing. We state this in the headline (§5) and report the mix/always/never split as channel counts.

## 3. Outcome: views-per-day

Latest known total views divided by days since publish. Heavily skewed by viral videos, so we report medians and the primary comparison is rank-based (one outlier can't swing it); a log-scale version is a secondary check.

**Low-view rule:** drop videos below a small view floor and report the drop count per side. An imbalance is a finding; floor-drop rates are also reported *within the matched pairs* (§5), since asymmetric attrition biases the matched contrast toward zero. Floor locked in the pre-reg.

**Limitations:** views-per-day is dominated by the early-life spike and measures total views, not watch-time. It can't see deleted/private videos (survivorship). A face may win the click without improving retention, which views-per-day can't separate.

**Age/timing trap (drives the §5 design).** Because views-per-day divides by age, if a channel's face videos cluster in a different period than its no-face videos (either direction), the timing gap leaks into the comparison. The time-matched design removes it; we report the per-pair publish-date gap as a diagnostic.

## 4. Inclusion / exclusion

| Filter | Rule | Why |
|---|---|---|
| Traffic | Exclude videos our classifier flags as ad-driven | Ad-driven views don't test whether the thumbnail earned the click. |
| Format | Long-form only; drop under ~3 minutes | Shorts are a different thumbnail surface; the floor also catches mislabeled Shorts. |
| Visibility | Public, not hidden or deleted | Not audience-facing otherwise. |
| Recency | Within 5 years | Keeps views-per-day comparable across thumbnail/algorithm eras. |
| Minimum age | At least 90 days old | So views-per-day has stabilized. Tested at 30/180 days. |
| Thumbnail | Image loads | No image, no face signal; excluded and counted. |
| Channel varies | ≥ ~20 qualifying videos, both styles present | The within-channel comparison only exists for channels that mix both (§2). Exact floors in the pre-reg. |

The ad-driven classifier is model-derived: we report its exclusion rate by face-presence, since a large face/no-face gap there would itself caveat the estimate. We likewise report the visibility-filter drop rate by face-presence: if underperforming face videos are pulled more often, survivors bias the face side upward, and the split bounds the visible asymmetry (it can't see already-deleted videos, so it bounds, not corrects).

**Population:** filled in at pre-registration from the holdout/exploration split, counted on metadata only.

## 5. Confounders

We classify each variable before controlling, because controlling the wrong one adds bias:

| Variable | Role | Control? |
|---|---|---|
| Channel size | confounder | Absorbed by the within-channel design. |
| Niche | confounder | Absorbed (a channel is ~one niche). |
| Era / period | confounder | Handled by the time-matched design + a publish-year sensitivity. |
| Video length | possible confounder | Sensitivity covariate, with/without. |
| Click-through rate | mediator | No, controlling it erases the effect. |
| Recommendation-shelf placement | collider | Never, controlling it manufactures correlation. |
| Title / topic style | residual confounder | Not fully removed by design; a stated limitation. |

**The "it's just topic" critique.** The obvious attack: creators put faces on reaction/personal videos and plain text on tutorials, so we'd be measuring topic. The within-channel comparison removes stable traits but not the time-varying choices bundled with a face. We tighten against it:

- **Primary design:** match each face video to the temporally nearest no-face video of the same channel within ±120 days, and compare the matched pairs. Holds era/phase fixed and defuses the §3 timing trap. We match in time rather than bucketing by calendar quarter to avoid an arbitrary grid where videos a few weeks apart fall on opposite sides of a boundary.
- **Feasibility gate (locked before touching views).** A channel contributes only if a face video has a no-face match inside the window; many switcher channels change style across months and may lack one. We count contributing channels on the holdout before any outcome number. If fewer than 30 contribute, the window widens once to ±240 days; below 30 again, the result is inconclusive. (30 is the bootstrap-stability floor.)
- **Robustness:** re-run within the same content format (and topic group where available). Survival weakens "it's just topic"; collapse is itself the finding.
- **Sensitivity:** the effect with and without publish-year and video length.
- **Placebo (negative control):** shuffle the face flag among the videos *within each channel's matched sets*, preserving the local face rate but breaking the video-to-flag link, and run the identical pipeline. A non-zero lift there means the pipeline manufactures lift from the matching structure; faces beating this shuffled baseline is the real test. It tests only that, not the topic confound: the shuffle breaks the face/topic link the critique relies on, so topic stays addressed only partially (by the time-matched design + the within-format run) and remains a stated residual confounder. (A content placebo like thumbnail color is rejected: color plausibly affects clicks, so it isn't outcome-inert.)

**Locked headline wording** (we keep these qualifiers even when the number lands clean):

> *"Among channels that use both face and no-face thumbnails, comparing videos from the same channel published within [the actual matched window, e.g. four months] of each other, those with a face get a median X% more views-per-day. This is an association, not a controlled test: creators may pair faces with other choices, such as topic and title, that we cannot fully separate."*

The headline names the window actually used (±120 or the ±240 fallback), never a generic "same period," so the fallback can't inflate the apparent tightness of the control.

The bare "videos with a face do better within a channel" is not allowed as a headline.

## 6. Locked holdout (by channel)

Hold out a fixed ~20% of qualifying channels by a deterministic function of the channel, locked before exploration. All exploration, detector tuning, and robustness happen on the other 80%; the headline is computed once on the holdout.

Split by whole channels, never random videos (a random-video split puts the same channel on both sides and leaks its signal). Previously-looked-at channels are forced onto the exploration side. Faces is a global feature (not per-channel tuned), so whole-channel holdout is the right unit. The headline re-runs the within-channel time-matched comparison inside the holdout channels, with a channel-resampled interval.

## 7. Face count: presence vs. intensity

- **What counts as "a face" (size threshold, locked 2026-06-13).** A detection counts only if its bounding box is at least **T = 2.0%** of the thumbnail area (and clears the 0.50 detector-confidence floor). This was an open definition the spec originally left implicit; it is fixed by a no-view-data size-calibration pass (see preregistration Transparent Changes) and reported as a sensitivity curve across T ∈ {0.5, 1.0, 2.0, 4.0}%. Below-T detections (tiny background faces, faces inside pictured photos/montage tiles) do not count toward presence or count. Box areas are stored at detection time so the curve needs no re-detection. "A face" is operationally whatever the detector recognizes: the face-detection model reliably fires on illustrated/cartoon faces as well as photographic ones (verified by inspecting its boxes), and we do not separate the two (not in the detector's output; infeasible by hand at cohort scale). Read every "face" result as "face-like object the detector recognizes," not "photographed human."
- **Separate the two.** Presence (none vs. one-or-more, where "one" means one face clearing T) is primary and carries the big jump. Count among face videos (1/2/3/4+) is secondary. Splitting them stops the none-to-one jump from masking the one-to-many shape.
- **Binning locked before the curve**, by distinct-channel counts measured without views: 1/2/3/4+, collapsing the top bin until each holds enough distinct channels and videos. High counts live in few channels, and tiny bins show extreme medians from noise alone.
- **Report the whole curve** (median per bin vs. the one-face reference) with channel-resampled intervals and a Jonckheere-Terpstra trend test computed on *per-channel* effects (one value per channel, to respect clustering). The headline is the curve's shape, not "4+ beats 1."
- **Count is heavily format-confounded** (3+ faces usually means a podcast/panel), so its primary version holds format constant or is flagged confounded. Detector undercount on crowded thumbnails is checked in the gate.

## 8. Thresholds and decision rules (locked in advance)

At our scale everything is statistically "significant," so the thresholds are the study.

- **Presence decision rule:** (a) the channel-resampled 95% interval excludes 0 (the effect is real), AND (b) the point estimate reaches **+10%** (it is meaningful). At this sample size (a) is near-automatic, so (b) is the operative bar. "Present but trivial" = real but under +10%. **"Inconclusive"** = interval wide enough that +10% sits inside it (a power failure, reported as inconclusive, never as a null). If the §5 feasibility gate stays under 30 contributing channels even at the widened window, the result is inconclusive, not trivial.
- **Count:** each additional-face step must move the median **≥ 5%** with its interval clear of 0 to count as a real step.
- **Cell minimums are in distinct channels, not videos** (channels are the independent unit).
- **Anti-fishing:** exactly two confirmatory analyses (presence, count shape), each one pre-specified spec on the holdout. Everything else (age cutoffs, format on/off, length covariate, subgroups) is robustness meant to show the headline doesn't move; subgroups are FDR-corrected and labeled exploratory. We keep a registry of every run. The winner's curse is defused by the holdout, provided the primary spec and the feasibility-gate fallback are locked before the holdout is touched.

## 9. Base-rate pairing

Any "X% of top-viewed videos use faces" chart ships the paired "X% of all videos" bar beside it. No top-performer percentage without its base rate.

## 10. Generalization

- **Sampling frame:** our channels are not a random sample of YouTube; they entered through our own funnel and skew business/creator-economy, English, mid-to-large.
- **Distributions reported twice:** size and niche distributions for all qualifying channels *and* for the narrower subset contributing to the primary time-matched estimate, so the disclosed representativeness matches the actual estimand.
- **Effect by niche:** reported as a spread across niches (median + range), not one blended number.

## 11. Data release (de-identified, ToS-compliant)

Per the lab-wide rule in the pre-registration protocol:

- **De-identified row dataset** alongside the aggregate tables. One row per video: hashed channel key, hashed video key, face-presence flag, face count, largest-face area %, views-per-day, publish month, **view-capture date (snapshot_date)**, niche. (Publish *month*, not exact date, so the ±120-day matching is reproducible while the date isn't a fingerprint. The view-capture date IS released in full: it is the measurement timestamp, not video metadata, so it carries no re-identification risk and is needed for transparency about when each VPD was measured. Most rows share one capture date; the column makes the spread explicit.) Keys are one-way keyed hashes (secret salt, never published), so a replicator sees which rows share a channel but can't recover the real IDs.
- **Why not raw IDs:** YouTube's API terms prohibit republishing their data keyed to real video/channel IDs with derived columns.
- **What it proves:** the statistics, not the measurement. A replicator can re-run our comparison and catch a coding error but can't re-verify our labels or view counts (that's the detector gate's job).
- **Re-identification isn't a risk:** views-per-day is a point-in-time snapshot, unrepeatable, so rows can't be matched back from anyone's own YouTube copy.
- [ ] Data release reviewed against the then-current API terms before the publish push.

## Detector-validation gate (before any face-to-views number)

A biased detector silently corrupts everything downstream. Random misses are harmless (they attenuate toward zero). The danger is misses **correlated with views**: if the detector reliably misses a kind of face (stylized, tiny, occluded) and those cluster at one end of the views range, the comparison bends unpredictably. Overall accuracy can't see this.

1. Run the detector over the cohort thumbnails (presence + count).
2. Hand-label two exploration-side samples: **(a)** enough per views band to estimate the miss rate within each band, and **(b)** an over-sample of hard cases (illustrated/cartoon/occluded/tiny) to measure their miss rate and where those styles sit in the views range.
3. Report overall precision/recall and recall within each views band; for count, exact + within-one accuracy and whether undercount tracks crowded thumbnails.
4. **Pass/fail (locked):** overall precision/recall clear a floor (candidate 0.90), AND the miss rate does not trend across the views range (the load-bearing check), AND misses don't pile up in one hard style at one end. On failure: recalibrate, or narrow to where the detector is even, before any outcome number.

A content-read feature can't leak the outcome into itself, but a views-correlated detector miss is the equivalent silent killer.

## Sign-off

- [x] Within-channel association; prior exposure in one line
- [x] Unit (video) + clustering (channel as resampling unit; aggregate + clustered-error + mixed-effects)
- [x] "Who it's about" limit; mix/always/never split reported as counts
- [x] Outcome (rank-based + log, medians); low-view rule with in-match attrition reporting; age/timing trap
- [x] Filters with rationale; ad-classifier exclusion rate by face-presence reported; channel-must-vary
- [x] Confounders classified; "it's just topic" defused by time-matched design (±120d, ±240d fallback, 30-channel gate) + permutation placebo
- [x] Count plan: presence vs. intensity, distinct-channel binning, per-channel trend test, format handling
- [x] Thresholds with explicit real/trivial/**inconclusive** decision rule; cell floors; anti-fishing
- [x] Base-rate pairing; holdout by channel; detector gate; generalization reported on the contributing subset; ToS-checked release
- [ ] → ready to write the pre-registration, committed and publicly tagged before touching views
