# Methodology: Faces in Thumbnails vs. Views

> The full methods for the study. The plan was registered and publicly timestamped before any
> view data was queried (see `preregistration.md`, tag `v0-preregistration`). This document
> describes what we did; the [design spec](./design-spec.md) explains why each choice was made.

## The question

Within a single channel, do videos whose thumbnail contains a human face get more views than
that same channel's videos without a face, and does the number of faces matter? "Put a face on
it" is constant thumbnail advice and rarely measured at scale with the channel difference
removed.

## Dataset

We analyzed **1,253,887 qualifying videos across 16,737 channels**. Of these, **1,189,217
videos across 16,705 channels** enter the analysis after two locked filters (a 10-view floor
and a 90-day minimum age, so views have settled), and that analysis frame is what every result,
every aggregate table, and the released dataset use. The channels are English-language
business and creator-economy channels drawn from our own dataset. They are **not a random
sample of YouTube** (see Limitations): they entered through our funnel and skew toward
English-speaking, business/creator-economy, mid-to-large channels. Every channel in the study
has at least 20 qualifying videos.

A video qualifies if it is:

- a regular long-form upload (not a Short),
- public (not unlisted, private, hidden, or deleted),
- organic (we exclude videos our traffic classifier flags as primarily ad-driven, because
  ad-driven views don't test whether the thumbnail earned the click),
- published between 90 days and 5 years before measurement (90 days so views-per-day has
  settled; 5 years so it stays comparable across thumbnail and algorithm eras),
- accompanied by a thumbnail image that loads.

"Long-form (not a Short)" is decided by the platform's own video-type label, not a duration
cutoff. As a result the cohort includes some short-duration (under three minutes) regular
videos; these are kept, and we report the result separately for short- and longer-duration
videos as a robustness check (see Results).

## Outcome

The outcome is **views**, measured at a single point in time (one capture, for almost the
entire cohort within a two-day window), reported alongside each video's age so the comparison
holds age constant (see "Why views, age-controlled" below). We report medians and work in log
space, because view counts are heavily skewed by viral videos; a single outlier cannot swing a
log/rank-based comparison.

## The face measurement

Each thumbnail is run through a face-detection model. A face counts toward "has a face" only if
the detection clears the model's confidence floor **and** the face's bounding box is at least
**2% of the thumbnail area**. This size threshold was fixed before any view data was examined,
by having a person mark detected faces as "counts / doesn't" purely on their rendered size. We
report the headline across a range of size thresholds (0.5%, 1%, 2%, 4%) so the finding cannot
hinge on one cutoff. Tiny background faces and faces inside pictured photos or montage tiles do
not count.

The detector fires on illustrated and cartoon faces as well as photographic ones, and we do not
separate the two (that distinction is not in the detector's output and a human pass over more
than a million videos is infeasible). Read every "face" result as "a face-like object the
detector recognizes," not strictly "a photographed human." This is a property of the detector
applied identically to every video, so it cannot bias a within-channel comparison.

**Detector validation (run before any face-to-views number).** We hand-labeled a 1,100-thumbnail
sample, stratified across the views range, and measured the detector against it: precision 0.97,
recall 0.99 for face presence, and (the load-bearing check) the miss rate does **not** trend
across the views range (no significant recall-vs-views slope). A detector whose misses
correlated with views could manufacture a face-to-views pattern out of nothing; ours does not.
The detector does undercount faces on crowded (3-or-more-face) thumbnails ~47% of the time,
which is why face *count* is treated as a secondary, confounded analysis and presence is the
headline.

## The comparison

**The unit is the video; the channel is the cluster.** Videos in the same channel are not
independent (shared creator, audience, niche, cadence), so we never treat videos as independent
observations. Every confidence interval uses the **channel** as the resampling unit.

**The headline is within-channel.** We compare a channel's face videos to its own no-face videos,
which cancels every stable channel trait (size, niche, audience, production quality) and so
can't be dismissed as "big channels just use faces more." A within-channel comparison only
exists for channels that use *both* styles; channels that always or never use a face drop out,
so the result describes channels that mix both (we report that split).

**Why views, age-controlled, rather than raw views-per-day.** We pre-registered views-per-day
(views ÷ age) as the outcome. But the whole cohort was measured on a single clock, so a video's
age is really *when we captured its views*, not a behavior of the video, and dividing by it
puts that measurement timing into the outcome. The headline estimator therefore removes age
explicitly instead: a channel-fixed-effects regression of **log(views) on the face flag plus
log(age)**. Channel fixed effects absorb every stable between-channel difference; the age term
removes the measurement-timing artifact. This is the *same model* as an age-controlled
views-per-day regression (switching the outcome from views-per-day to views only shifts the age
coefficient by exactly one, leaving the face effect identical), so it is a reframing that keeps
the artifact out of the outcome, not a different specification. We show the naive (no
age-control) and a strictly age-matched-pair version alongside it; all agree. This deviation
from the pre-registered outcome is logged in `preregistration.md`.

**Confidence intervals.** A whole-channel bootstrap: resample channels with replacement (never
videos), refit, repeat 10,000 times (fixed seed). Channels are the independent unit, so they are
the resampling unit. With more than a million videos, statistical significance is automatic for
any non-zero effect, so we de-emphasize p-values and report effect sizes, channel-clustered
intervals, and a practical-significance threshold (a ±10% effect) declared in advance.

## The holdout

A fixed ~20% of channels were set aside by a deterministic rule before any exploration, and the
headline number was computed on them **once**, with the identical analysis code, after the spec
was frozen on the other 80%. Channels we had looked at in any prior internal work were forced
out of the holdout. The exploration result is the confirming companion; the held-out number is
the headline.

## Robustness

The headline was re-checked under: a 99th-percentile winsorization, dropping the largest 1% of
channels, the short- vs. longer-duration split, and the size-threshold curve. A
permutation placebo (shuffling the face flag within each channel) confirmed the matching
machinery does not manufacture an effect. See `validation-log.md` (internal) for the full battery;
the public binned tables are in `aggregates/`.

## Limitations (stated plainly)

- **Observational, not causal.** A face is a creator's choice; we randomized nothing. Within a
  channel, face and no-face videos still differ in bundled ways (topic, title, packaging) we
  cannot fully separate. Read every result as "associated with," never "causes."
- **Sampling frame.** English business/creator-economy channels from our own funnel, skewed
  mid-to-large. The finding may not transfer to other languages, niches, or very small channels.
- **Outcome.** Views measured once; we cannot see watch-time, and we cannot see videos that were
  deleted or made private (survivorship). Visible attrition was symmetric across face/no-face,
  so it does not explain the result, but the already-deleted tail is unobservable by definition.
- **"Face" means what the detector recognizes** (including cartoons), not strictly a photographed
  human.

## Reproducing the statistics

The `aggregates/` directory holds the binned tables behind every chart, and `dataset/` holds a
de-identified row dataset (channel and video identifiers replaced by keyed one-way hashes, so the
channel-clustering structure survives but no real YouTube identifier is republished). A
replicator can re-run our within-channel contrast, clustering, and bootstrap and catch a coding
error. They **cannot** independently re-verify our face labels or view counts from the dataset
(the real identifiers and thumbnails are not in it): that is what the detector-validation gate
is for. The dataset proves the *method*, not the *measurement*. See `dataset/README.md`.
