# Design Spec: Faces in Thumbnails vs. Views-per-Day

> Phase 0 + Phase 1 deliverable. Completed before the pre-registration and before any query touching the outcome distribution.
> The face-detection signal does not exist yet (it must be built), so this spec also locks a **detector-validation gate** that runs before any face-to-views number.

## Research question (Phase 0)

**The question:** Within a channel, do videos whose thumbnail contains a human face get more views-per-day than videos whose thumbnail does not, and does the number of faces matter?

**Why it matters:** "Put a face on it" is one of the most widely repeated rules about thumbnails. It is asserted constantly and almost never measured at scale with the channel difference removed. A clean within-channel number either backs the conventional wisdom with a citable figure or punctures it. Both outcomes are worth publishing: a channel-controlled face-to-views effect is not something that has been put on the record.

**Why we can answer it:** we have the data and the infrastructure to test it that most people don't, hundreds of thousands of channels with per-video view history, and the ability to detect faces on every thumbnail and compare faces to views within each channel. That within-channel comparison is the part a casual analysis can't do.

**Question-selection checklist:**
- [x] On-brand (thumbnail performance, our core domain; needs our scale)
- [x] Citable (answer is a concrete "median X% more views-per-day" stat)
- [x] Defensible (framed as a within-channel association; no causal claim)
- [x] Counter-intuitive or benchmark-filling (channel-controlled face effect is unpublished)
- [x] Written down before peeking at outcome distributions

**Prior exposure (stated honestly, briefly):** we have looked at faces in thumbnails before, on limited datasets and in a limited way, including some vision-model analysis. We do not know the answer to this study, and in particular we have no read on the effect size; our loose prior, nothing more, is that faces probably matter less than the conventional wisdom claims. We note this so the pre-registration is not mistaken for a claim of blindness. The real protection is the locked whole-channel holdout below (a number we have genuinely not seen), and the channels from that prior look are excluded from the holdout. We do not try to catalog general familiarity with YouTube data; only this specific prior look at this specific relationship is worth noting.

## Study design (Phase 1)

### 1. Observational vs. experimental

Observational. Every finding is correlational by construction. A face is a content choice the creator made; we observe the choice and the outcome, we randomize nothing. The within-channel design strengthens the association but does not make it causal (a creator who adds a face may also be changing topic, era, or effort at the same time, see §5).

### 2. Unit of analysis + clustering

**The row is the video.** The claim is about a per-video thumbnail choice, so the video is the unit. The channel is not the unit; it is the cluster the videos sit inside. (Working at the channel level instead, for example correlating a channel's share of face-thumbnails with its average views, mixes two different levels and is a classic way Simpson's paradox sneaks in. We stay at the video level and bring the channel in as structure.)

**Videos in the same channel are not independent.** They share a creator, an audience, a niche, an upload cadence, and a subscriber base. Treating millions of videos as millions of independent data points pretends we have far more information than we do, and makes every confidence interval far too narrow (the over-count grows with how many videos each channel contributes; for a channel of ~50 videos it can make an interval roughly four times too tight). So the real independent unit is closer to the channel than the video. Every confidence interval in this study accounts for that, with the channel as the resampling unit, never the video. The lead method computes the effect within each channel and then summarizes across channels (median plus a bootstrap that resamples whole channels); a clustered-error model and a mixed-effects model are reported as agreement cross-checks.

**The headline is a within-channel comparison.** Comparing face vs. no-face videos *inside the same channel* automatically cancels out every stable thing about that channel, its size, its niche, its audience, its production quality, so the result cannot be dismissed as "big channels just use faces more." The all-channels-pooled comparison is reported too, but only as a deliberately more-confounded point of contrast, never as the headline.

**Who the within-channel number is actually about.** A within-channel comparison can only be computed on channels that *vary*: a channel that always uses faces, or never does, offers no face-vs-no-face contrast and drops out entirely. So the number describes the channels that *mix* both styles, call them the experimenters. It does not describe always-face channels or never-face channels. This is a real limit on who the finding generalizes to, not a technicality, and it cuts against the most interesting audience: a faceless-compilation channel deciding whether to start using faces contributes nothing to the estimate. We do not hide this. We state it in the headline wording (§5), and we report, as a simple count, what fraction of qualifying channels mix both styles vs. always vs. never, and how the mixers differ in size and niche from the rest. (These are counts of channels and videos only; they do not require looking at the views distribution.)

### 3. Outcome metric

**Metric:** views-per-day = a video's latest known total view count divided by the number of days since it was published. This normalizes for the fact that older videos have had more time to accumulate views.

**Skew handling:** views-per-day is dominated by a handful of viral videos, so an average is misleading. We report medians and percentiles, and the primary comparison is rank-based (it compares the *order* of videos, so a single viral outlier cannot swing it). A log-scale version is reported as a secondary check.

**Zero / very-low-view handling (decided in the pre-registration, not left to chance).** A rank-based comparison needs a rule for the near-zero tail, because the choice of floor can quietly bias the result if no-face videos are disproportionately the duds. The 90-day minimum age (below) makes true zero-view videos rare. The rule: drop videos below a small view floor, and report how many were dropped on each side (face vs. no-face), because an imbalance there is itself a finding. The rank-based comparison is robust to the exact floor; a log-scale version is reported to show the headline does not move with the choice.

**Known limitation:** views-per-day normalizes for age but is still dominated by a video's early-life spike, and it measures total views, not watch-time or how long people stayed. It also cannot see videos that were deleted or made private (survivorship, stated in the methodology). A face might win the *click* without improving retention, and views-per-day cannot separate those. Acknowledged in the report.

**The age / face-use timing trap (this drives the primary design in §5).** Because views-per-day divides by age, a newer video reads higher simply because it is closer to its early-life spike. If, *within a channel*, face videos cluster in a different time period than no-face videos, in either direction, that timing difference shows up as a views-per-day difference that has nothing to do with faces. We make no assumption about which way this runs (whether a given channel's face videos are newer or older), and we do not assume any industry-wide trend. We simply remove the risk by comparing faces to no-faces *from the same channel in the same time period* (the primary design), and we *measure* it directly: we report, per channel, the gap between the average publish date of face vs. no-face videos, so a reader can see whether and which way the two groups are time-separated.

### 4. Sampling & inclusion/exclusion

Every filter is a bias decision, so each carries its rule and its reason:

| Filter | What we keep | Why |
|---|---|---|
| Traffic source | Organic views only (not ads, notifications, or external links) | The question is "did the thumbnail earn the click." Including non-organic traffic roughly halves any real thumbnail signal. |
| Format | Long-form videos only | Shorts have a different (often absent) thumbnail surface and a different velocity regime. |
| Duration floor (anti-Shorts) | Drop anything under ~3 minutes, even if it is labeled long-form | The long-form/Shorts label can be wrong or missing. A misclassified Short has no real thumbnail and corrupts both the face signal and the velocity. Belt-and-suspenders; the count removed is reported. Shorts are not analyzed here at all (leaving that door open invites cherry-picking later); a Shorts study would be its own pre-registration. |
| Visibility | Public videos that are live on the channel (not hidden, not deleted) | Non-public and removed videos are not audience-facing. |
| Recency | Published within the last 5 years | Keeps views-per-day comparable; the older thumbnail and recommendation regime is a different world. |
| Minimum age | Published at least 90 days ago | So views-per-day has stabilized past the early-life spike. (Exact threshold locked in the pre-reg; tested at 30 and 180 days as sensitivity.) |
| Thumbnail available | The thumbnail image actually loads | A missing thumbnail yields no face signal; excluded and counted (survivorship disclosure). |
| Channel must vary | Channel has at least ~20 qualifying videos AND uses both face and no-face thumbnails (a floor on each side) | The within-channel comparison only exists for channels that mix both styles (see §2). Below ~20 videos a mixer might have a single face video, making the within-channel comparison rest on one observation. Exact minimum and per-side floor locked in the pre-reg. |

**Resulting population:** to be filled in at pre-registration time from the holdout/exploration split, counted on channel and video metadata only (how many qualifying videos and channels there are), without looking at the views distribution.

### 5. Confounders

The relationship under study is: does a face in the thumbnail relate to views-per-day. Before deciding what to control for, we classify each candidate variable, because controlling the *wrong* thing injects bias rather than removing it.

A simple causal sketch:

- **Channel size, niche, and era** each influence both whether a creator uses faces and how many views they get. These are genuine **confounders**, and the within-channel + same-period design removes them for free (they are all properties of "this channel at this time").
- **Click-through rate (CTR)** sits *on the path* from face to views, a face plausibly works *by* raising CTR. That makes it a **mediator**. Controlling for it would erase the very effect we are studying ("holding CTR constant, faces don't matter" is both true and useless), so we do not control it. It may appear in a separate, clearly-labeled mechanism section.
- **Whether a video landed on a recommendation shelf** is a *common consequence* of both a good thumbnail and high views. That makes it a **collider**, and controlling for it would manufacture a fake correlation. We never control it.

| Variable | Role | Control it? |
|---|---|---|
| Channel size | confounder | Yes, but absorbed automatically by the within-channel design; entered explicitly only in the pooled robustness comparison. |
| Niche / topic | confounder | Yes, absorbed by the within-channel design (a channel is roughly one niche); explicit control in the pooled comparison. |
| Era / time period | confounder | Yes, handled by the same-period restriction (below) and a publish-year sensitivity. |
| Video length | possible confounder of packaging style | Sensitivity covariate; reported with and without. |
| Click-through rate | mediator | No. Controlling it erases the effect. |
| Recommendation-shelf placement | collider | Never. Controlling it manufactures correlation. |
| Title / topic style | residual confounder | The within-channel + same-period design does not fully remove this; stated as a limitation. |

**Lead with the within-channel comparison**, and report the pooled (all-channels) version beside it. If a control swings the estimate, that swing is information.

**The "it's just topic" critique, defused by design, not just disclosed.** The most obvious attack on this study is: *"creators put faces on their reaction and personal videos and plain text on their tutorials, so you measured topic, not faces."* A bare within-channel comparison has no answer to that, because it removes stable channel traits but not the *time-varying choices a creator bundles with the face* (topic, title style, effort). So the primary design tightens it:

- **Primary design:** compare face vs. no-face videos **from the same channel in the same time period**. This holds the era and the channel's phase roughly fixed and directly defuses the age/face-trend trap from §3. This is the headline number.
- **Supporting robustness:** re-run the comparison within the same *content format* (and, where available, the same topic group). If the face effect survives holding format constant, "it's just topic" largely falls away. If it collapses, that *is* the finding and we report it.
- **Covariate sensitivity (required, not optional):** report the face effect with and without publish-year and video length.
- **Placebo / negative control (the strongest cheap defense):** run the identical within-channel pipeline on a thumbnail feature that has no plausible reason to drive views but is bundled with the same choices (candidate: "the thumbnail is mostly blue," or an image-saturation band). If the placebo shows the same lift as faces, we are probably measuring the bundle, not faces, and we say so. If faces clearly beat the placebo, the bundle critique weakens.

**Locked headline wording** (it encodes both the "experimenters only" limit and the bundle caveat; we do not quietly drop these qualifiers when the number comes back clean):

> *"Among channels that use both face and no-face thumbnails, comparing videos from the same channel published in the same period, those with a face get a median X% more views-per-day. This is an association, not a controlled test: creators may pair faces with other choices, such as topic and title, that we cannot fully separate."*

The bare claim "videos with a face do better within a channel" is **not** allowed as a headline: it over-generalizes to channels that never mix styles and ignores the bundled-choice confound.

### 6. Locked holdout (by channel)

**The rule:** hold out a fixed ~20% of qualifying channels, chosen by a deterministic function of the channel so the same channels always land in the holdout, locked before any exploration. All exploratory analysis, detector tuning, and robustness searching happen on the other 80%. The headline number is computed once, on the holdout, and reported.

**Why hold out whole channels, not random videos:** a random-video split would put the same channel on both sides, leaking channel-level signal across the train/test line (and the channel is most of the variance). The split has to be by the independent unit, the channel.

**Previously-looked-at channels are forced out of the holdout.** The handful of channels from the earlier internal exploration are kept on the exploration side and can never enter the holdout, because we have already seen their numbers. This is encoded in the split, not left to memory.

**This is a global feature** (one relationship across all channels, not a per-channel-tuned score), so the holdout is whole channels, the standard case in the pipeline protocol.

**Committed before exploration:** recorded by the commit/tag of this file and the pre-registration.

### 7. The face-count analysis (presence vs. intensity)

Face *count* is a secondary claim and is more exposed to confounding than mere presence, so it gets its own plan:

- **Separate presence from intensity.** "Has a face at all" (none vs. one-or-more) is the primary claim and carries the big jump. "How many faces" (1 vs 2 vs 3 vs 4+, among videos that have a face) is the secondary claim. Keeping them apart stops the large none-to-one jump from masking the shape of the one-to-many curve.
- **Bin sizes locked before seeing the curve, by distinct-channel count.** Candidate bins 1 / 2 / 3 / 4+, collapsing the top bin upward until each remaining bin holds enough *distinct channels* (and enough videos) to be stable. The reason: the highest counts live in very few channels, and the smallest bins naturally show the most extreme medians just from noise, which would manufacture a fake "more faces = more (or fewer) views" headline.
- **Report the whole curve** (absolute median views-per-day per bin, each vs. the one-face reference) with channel-resampled confidence intervals, plus a formal test for a monotone trend rather than cherry-picking a high-vs-low contrast. The headline is the *shape*, not "4+ beats 1."
- **Count is heavily format-confounded:** three or more faces usually means a podcast, panel, or collab, a fundamentally different video type. So the count curve's primary version holds *format* constant, or is explicitly flagged as format-confounded. The detector's tendency to undercount crowded thumbnails is checked in the detector gate.

### 8. Effect sizes & thresholds (locked in advance)

At our scale, statistical significance is meaningless (everything is "significant"), so the thresholds are the actual study. Candidates, finalized in the pre-reg:

- **Presence threshold:** the within-channel, same-period effect must clear **+10% median views-per-day** to count as a meaningful, headline-worthy effect. Below that it is "present but trivial", a face moving views by under 10% is not "put a face on it" advice.
- **Count threshold:** each additional-face step must move the median by at least **5%** (with a confidence interval clear of zero) to count as a real step.
- **Minimum cell sizes are counted in distinct channels, not videos** (channels are the independent unit): the presence comparison needs a channel to have at least ~20 videos with both styles present; each count bin needs enough distinct channels for the channel-resampling interval to mean something.
- **Guarding against fishing.** Exactly two analyses are confirmatory: the presence effect and the count-curve shape, each with one pre-specified version, computed on the holdout. *Everything else*, alternative age cutoffs, format-on/off, the length covariate, per-niche and per-size subgroups, is robustness whose job is to show the headline doesn't move, never to hunt for a bigger number. Subgroup analyses are corrected for multiple comparisons and labeled exploratory. We keep a lab-wide registry of every analysis run. The "winner's curse" (picking the best-looking spec) is defused by computing the headline on the holdout, *provided the primary spec is fixed before the holdout is touched*, which the pre-registration and the public pre-reg push enforce.

### 9. Base-rate pairing (a chart rule, easy to forget)

Any "X% of top-viewed videos use faces" chart must show the paired "X% of *all* videos use faces" bar right beside it. The headline never states "N% of top videos have faces" without "vs. M% of all videos." Pre-registered.

### 10. Who this generalizes to (external-validity honesty)

- **State the sampling frame plainly.** Our channels are not a random sample of YouTube; they entered through our own funnel and skew toward business/creator-economy, English, and mid-to-large channels. The report ships the channel size and niche distributions so a reader can judge how far the finding travels.
- **Report the effect by niche, as a feature.** The face effect almost certainly differs by niche (stronger for personality-driven channels, weaker for ambient/music/compilation). We report the spread of the per-niche effect (median and range across niches) rather than one blended number. This is more honest, more citable ("faces lift views in X of Y niches; strongest in Z"), and it directly addresses the "who does this describe" limit from §2.

### 11. Data release (de-identified, ToS-compliant)

Per the lab-wide rule in the pre-registration protocol:

- **We release a de-identified, methods-reproduction dataset** alongside the binned aggregate tables. Each row is one video: a hashed channel key, a hashed video key, the face-presence flag, the face count, views-per-day, the publish quarter, and the niche. The channel and video keys are one-way keyed hashes (a secret salt we never publish), so a replicator can see which rows share a channel (the part the statistics depend on) but cannot recover the real YouTube IDs.
- **Why not the raw rows or real IDs:** the YouTube API terms prohibit republishing their data keyed to real video/channel IDs alongside derived columns. Removing the IDs takes the rows out of that category. Verified June 2026; re-checked per study.
- **Honest framing:** the dataset reproduces our *statistics*, not our *measurement*. A replicator can re-run the within-channel comparison and the clustering and catch a coding or specification error; they cannot re-fetch the thumbnail or the view count to verify our face labels or our views numbers. The defense of the measurement is the detector-validation gate, not the dataset.
- **Re-identification is not a real risk:** views-per-day is a point-in-time snapshot (the exact views at the moment we captured them), which is unrepeatable, so no one can match the rows back to real videos from their own copy of YouTube.
- [ ] **Final legal glance:** data release reviewed against the then-current API terms before the publish push (the terms can change).

## Detector-validation gate (before any face-to-views number)

The face signal is something we build, so a biased detector would silently corrupt every downstream number. The dangerous failure is **not** poor overall accuracy, random misses just add noise and pull the effect *toward zero* (which is conservative). The real danger is detector error that is **correlated with views**: if the detector reliably misses a certain *kind* of face (stylized, illustrated, tiny, partly hidden) and those happen to cluster among high-view or low-view videos, then a true-face video gets mislabeled as no-face *more often at one end of the views range*, which bends the result in a direction we cannot predict. A great overall recall number says nothing about whether the misses are spread evenly across the views range or piled up at one end. So the gate measures that, not just overall accuracy.

Before computing any face-to-views statistic:

1. Run the face detector over the cohort thumbnails to produce the face-presence flag and the face count.
2. Hand-label two samples, both drawn only from the **exploration** side (never the holdout):
   - **(a) Spread across the views range.** Label enough thumbnails in each views band to estimate the miss rate *within each band*. (A flat random sample of 200 yields only a handful of misses total, too few to see whether they cluster.)
   - **(b) Over-sample the hard cases.** Deliberately pull extra illustrated / cartoon / occluded / tiny-face thumbnails, the kinds the detector is most likely to miss, and measure the miss rate on those, plus where those styles sit in the views range.
3. Report: overall precision/recall for face presence **and the recall within each views band**; for the count, exact-match and within-one accuracy **and** whether undercounting is tied to crowded (podcast/panel) thumbnails.
4. **Pass/fail (locked in advance):**
   - overall precision and recall clear a floor (candidate 0.90), **and**
   - the miss rate does **not** trend across the views range (this is the load-bearing check, it is what licenses treating the detector error as harmless noise), **and**
   - misses do not pile up in one hard style that itself sits at one end of the views range.
   - If any fails: recalibrate the detector, or narrow the study to the channels/niches where the detector is even, before any outcome number.

This gate is the face study's equivalent of a leakage audit: a content-read feature like "is there a face" cannot leak the outcome into itself, but a views-correlated detector miss is the equivalent silent killer, and overall accuracy will not catch it.

## Sign-off

- [x] Question on-brand / citable / defensible / benchmark-filling, written down; prior exposure stated honestly (one line, no over-cataloging)
- [x] Unit (video) + clustering (channel as the resampling unit; within-channel-then-aggregate, plus clustered-error and mixed-effects cross-checks)
- [x] "Who it's about" limit named: the comparison describes channels that mix both styles; the mix/always/never split is reported as plain counts
- [x] Outcome (views-per-day, rank-based primary + log secondary, medians) + zero-view rule + the age/face-trend trap
- [x] Filters with rule + rationale; channel-must-vary requirement
- [x] Confounders classified (size/niche/era = confounders absorbed by design; CTR = mediator; shelf = collider); the "it's just topic" critique defused by the same-period primary design + a placebo control
- [x] Face-count plan: presence vs. intensity, distinct-channel binning, monotone-trend test, format handling
- [x] Thresholds locked (presence +10%, count step +5%), distinct-channel cell floors, anti-fishing accounting
- [x] Base-rate pairing on every "% of top videos" chart
- [x] Holdout locked by channel; previously-looked-at channels excluded
- [x] Detector-validation gate (miss rate must be even across the views range) before any outcome number
- [x] Sampling frame stated plainly + per-niche reporting
- [x] Data release de-identified and ToS-checked
- [ ] → ready to write the pre-registration, committed and publicly tagged before touching the views distribution
