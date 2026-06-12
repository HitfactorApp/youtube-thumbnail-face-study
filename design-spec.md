# Design Spec: Faces in Thumbnails vs. Views-per-Day

> Written before the pre-registration and before any query touching views. The face signal must be built, so this spec also locks a detector-validation gate that runs before any face-to-views number.

## The question

Within a channel, do videos with a human face in the thumbnail get more views-per-day than videos without, and does the number of faces matter? "Put a face on it" is repeated constantly as thumbnail advice and rarely measured at scale with the channel difference removed. A clean within-channel number either backs it or punctures it.

**Prior exposure:** we have looked at faces in thumbnails before, on limited data and in a limited way, including some vision-model analysis. We do not know the answer or the effect size; our loose prior is that faces matter less than the advice claims. We note this so the pre-registration is not read as a claim of blindness. The protection is the locked whole-channel holdout below, and the channels from that prior look are excluded from it.

## 1. Observational, not experimental

Every finding is correlational. A face is a creator's choice; we observe it and the outcome, we randomize nothing. The within-channel design strengthens the association but does not make it causal, a creator who adds a face may change topic, era, or effort at the same time (see §5).

## 2. Unit and clustering

**The row is the video** (the claim is about a per-video thumbnail choice). The channel is the cluster, not the unit; working at the channel level instead invites Simpson's paradox.

**Videos in the same channel are not independent** (shared creator, audience, niche, cadence). Treating millions of videos as independent makes confidence intervals far too narrow, roughly 4x too tight for a channel of ~50 videos. So every interval uses the channel as the resampling unit, never the video: the lead method computes the effect within each channel and summarizes across channels (median + a bootstrap that resamples whole channels), with a clustered-error model and a mixed-effects model as cross-checks.

**The headline is a within-channel comparison.** Comparing face vs. no-face videos inside the same channel cancels every stable channel trait (size, niche, audience, production quality), so it can't be dismissed as "big channels just use faces more." The pooled all-channels comparison is reported only as a more-confounded contrast.

**Who the number describes.** A within-channel comparison only exists for channels that use *both* styles; always-face and never-face channels drop out. So the effect describes channels that mix both, not all creators, and a faceless channel deciding whether to start contributes nothing. We state this in the headline (§5) and report the mix/always/never split as plain channel counts.

## 3. Outcome: views-per-day

Latest known total views divided by days since publish (normalizes for age). It is heavily skewed by viral videos, so we report medians/percentiles and the primary comparison is rank-based (a single outlier can't swing it); a log-scale version is a secondary check.

**Low-view rule:** drop videos below a small view floor and report the drop count per side (face vs. no-face), since an imbalance there is itself a finding. The 90-day minimum age makes true zero-view videos rare. Exact floor locked in the pre-reg.

**Limitations:** views-per-day is still dominated by the early-life spike and measures total views, not watch-time. It can't see deleted/private videos (survivorship). A face may win the click without improving retention, which views-per-day can't separate.

**Age/timing trap (drives the §5 design).** Because views-per-day divides by age, if a channel's face videos cluster in a different period than its no-face videos (either direction, we assume neither), the timing gap leaks into the comparison. The same-period design (§5) removes it, and we report the per-channel publish-date gap between the two groups as a diagnostic.

## 4. Inclusion / exclusion

Each filter is a bias decision:

| Filter | Rule | Why |
|---|---|---|
| Traffic | Exclude videos our classifier flags as ad-driven; keep the rest | We don't have YouTube's traffic-source breakdown; we have a model that distinguishes ad-driven from organic. Ad-driven views don't test whether the thumbnail earned the click. (Model-derived, so it carries the same build-quality caveat as the detector.) |
| Format | Long-form only; drop videos under ~3 minutes | Shorts are a fundamentally different thumbnail surface. The duration floor also catches mislabeled Shorts. |
| Visibility | Public, not hidden or deleted | Not audience-facing otherwise. |
| Recency | Published within 5 years | Keeps views-per-day comparable across thumbnail/algorithm eras. |
| Minimum age | At least 90 days old | So views-per-day has stabilized. Tested at 30/180 days. |
| Thumbnail | Image loads | No image, no face signal; excluded and counted. |
| Channel varies | ≥ ~20 qualifying videos and uses both face and no-face thumbnails | The within-channel comparison only exists for channels that mix both (see §2). Exact minimum and per-side floor in the pre-reg. |

**Population:** filled in at pre-registration from the holdout/exploration split, counted on metadata only, without looking at views.

## 5. Confounders

We classify each candidate variable before controlling, because controlling the wrong one adds bias:

| Variable | Role | Control? |
|---|---|---|
| Channel size | confounder | Absorbed by the within-channel design; explicit only in the pooled comparison. |
| Niche | confounder | Absorbed (a channel is ~one niche). |
| Era / period | confounder | Handled by the same-period restriction + a publish-year sensitivity. |
| Video length | possible confounder | Sensitivity covariate, reported with/without. |
| Click-through rate | mediator | No, controlling it erases the effect we're studying. |
| Recommendation-shelf placement | collider | Never, controlling it manufactures correlation. |
| Title / topic style | residual confounder | Not fully removed by design; stated as a limitation. |

Lead with the within-channel comparison; report the pooled version beside it.

**The "it's just topic" critique.** The obvious attack is that creators put faces on reaction/personal videos and plain text on tutorials, so we'd be measuring topic, not faces. The within-channel comparison removes stable traits but not the time-varying choices bundled with a face. We tighten against it:

- **Primary design:** compare face vs. no-face videos from the same channel in the same period. Holds era/phase fixed and defuses the §3 timing trap. This is the headline.
- **Robustness:** re-run within the same content format (and same topic group where available). If the effect survives, "it's just topic" weakens; if it collapses, that is the finding.
- **Sensitivity:** report the effect with and without publish-year and video length.
- **Placebo:** run the identical pipeline on a thumbnail feature with no plausible link to views but bundled with the same choices (e.g. "mostly blue"). If it shows the same lift as faces, we're measuring the bundle; if faces clearly beat it, the critique weakens.

**Locked headline wording** (we don't drop these qualifiers when the number lands clean):

> *"Among channels that use both face and no-face thumbnails, comparing videos from the same channel published in the same period, those with a face get a median X% more views-per-day. This is an association, not a controlled test: creators may pair faces with other choices, such as topic and title, that we cannot fully separate."*

The bare "videos with a face do better within a channel" is not allowed as a headline.

## 6. Locked holdout (by channel)

Hold out a fixed ~20% of qualifying channels by a deterministic function of the channel, locked before exploration. All exploration, detector tuning, and robustness happen on the other 80%; the headline is computed once on the holdout.

Split by whole channels, never random videos (a random-video split puts the same channel on both sides and leaks its signal). The previously-looked-at channels are forced onto the exploration side and can never enter the holdout. Faces is a global feature (not per-channel tuned), so whole-channel holdout is the right unit.

Reading the within-channel headline off held-out channels: re-run the within-channel same-period comparison inside the holdout channels and report that (with a channel-resampled interval).

## 7. Face count: presence vs. intensity

- **Separate the two.** Presence (none vs. one-or-more) is primary and carries the big jump. Count among face videos (1/2/3/4+) is secondary. Splitting them stops the none-to-one jump from masking the one-to-many shape.
- **Binning locked before seeing the curve, by distinct-channel count:** 1/2/3/4+, collapsing the top bin until each holds enough distinct channels and videos. High counts live in few channels, and tiny bins show extreme medians from noise alone.
- **Report the whole curve** (median per bin vs. the one-face reference) with channel-resampled intervals and a monotone-trend test. The headline is the curve's shape, not "4+ beats 1."
- **Count is heavily format-confounded** (3+ faces usually means a podcast/panel), so its primary version holds format constant or is flagged confounded. Detector undercount on crowded thumbnails is checked in the gate.

## 8. Thresholds (locked in advance)

At our scale everything is statistically "significant," so the thresholds are the study:

- **Presence:** the within-channel same-period effect must clear **+10% median views-per-day** to count as meaningful; below that it's "present but trivial."
- **Count:** each additional-face step must move the median **≥ 5%** with an interval clear of zero to count as a real step.
- **Cell minimums are in distinct channels, not videos** (channels are the independent unit).
- **Anti-fishing:** exactly two confirmatory analyses (presence, count shape), each one pre-specified spec on the holdout. Everything else (age cutoffs, format on/off, length covariate, subgroups) is robustness meant to show the headline doesn't move; subgroups are FDR-corrected and labeled exploratory. We keep a registry of every analysis run. The winner's curse is defused by the holdout, provided the primary spec is fixed before the holdout is touched.

## 9. Base-rate pairing

Any "X% of top-viewed videos use faces" chart ships the paired "X% of all videos use faces" bar beside it. No top-performer percentage without its base rate.

## 10. Generalization

- **Sampling frame:** our channels are not a random sample of YouTube; they entered through our own funnel and skew business/creator-economy, English, mid-to-large. The report ships the size and niche distributions.
- **Effect by niche:** the effect likely differs by niche, so we report the spread across niches (median + range), not one blended number.

## 11. Data release (de-identified, ToS-compliant)

Per the lab-wide rule in the pre-registration protocol:

- **De-identified row dataset** alongside the aggregate tables. One row per video: hashed channel key, hashed video key, face-presence flag, face count, views-per-day, publish quarter, niche. Keys are one-way keyed hashes (secret salt, never published), so a replicator sees which rows share a channel but can't recover the real IDs.
- **Why not raw IDs:** YouTube's API terms prohibit republishing their data keyed to real video/channel IDs with derived columns. Removing the IDs takes the rows out of that category.
- **What it proves:** the statistics, not the measurement. A replicator can re-run our comparison and catch a coding error but can't re-verify our labels or view counts (that's what the detector gate is for).
- **Re-identification isn't a risk:** views-per-day is a point-in-time snapshot, unrepeatable, so the rows can't be matched back from anyone's own YouTube copy.
- [ ] Data release reviewed against the then-current API terms before the publish push.

## Detector-validation gate (before any face-to-views number)

A biased detector silently corrupts everything downstream. Random misses are harmless (they just attenuate toward zero). The danger is misses **correlated with views**: if the detector reliably misses a certain kind of face (stylized, tiny, occluded) and those cluster at one end of the views range, the comparison bends in an unpredictable direction. Overall accuracy can't see this.

Before any face-to-views statistic:

1. Run the detector over the cohort thumbnails (presence flag + count).
2. Hand-label two samples, both from the exploration side only: **(a)** enough per views band to estimate the miss rate within each band, and **(b)** an over-sample of hard cases (illustrated/cartoon/occluded/tiny) to measure the miss rate where it's most likely and where those styles sit in the views range.
3. Report overall precision/recall and recall within each views band; for count, exact + within-one accuracy and whether undercount tracks crowded thumbnails.
4. **Pass/fail (locked):** overall precision/recall clear a floor (candidate 0.90), AND the miss rate does not trend across the views range (the load-bearing check), AND misses don't pile up in one hard style at one end. On failure: recalibrate, or narrow to where the detector is even, before any outcome number.

This is the face study's leakage audit: a content-read feature can't leak the outcome into itself, but a views-correlated detector miss is the equivalent silent killer.

## Sign-off

- [x] Question framed as a within-channel association; prior exposure stated in one honest line
- [x] Unit (video) + clustering (channel as resampling unit; aggregate + clustered-error + mixed-effects)
- [x] "Who it's about" limit named; mix/always/never split reported as counts
- [x] Outcome (views-per-day, rank-based + log, medians); low-view rule; age/timing trap
- [x] Filters with rationale (traffic = our ad-vs-organic classifier, not YouTube's source data); channel-must-vary
- [x] Confounders classified; "it's just topic" defused by same-period design + placebo
- [x] Count plan: presence vs. intensity, distinct-channel binning, trend test, format handling
- [x] Thresholds (+10% presence, +5% count step), distinct-channel cell floors, anti-fishing
- [x] Base-rate pairing; holdout by channel (prior channels excluded); detector gate; sampling frame; ToS-checked data release
- [ ] → ready to write the pre-registration, committed and publicly tagged before touching views
