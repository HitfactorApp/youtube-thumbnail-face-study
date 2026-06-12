# Design Spec, Faces in Thumbnails vs. Views-per-Day

> Phase 0 + Phase 1 deliverable. Completed before the pre-registration and before any query touching the outcome distribution.
> The face-detection signal does not exist yet (must be built), so this spec also locks a **detector-validation gate** that runs before any face→VPD number.

## Research question (Phase 0)

**The question:** Within a channel, do videos whose thumbnail contains a human face get more views-per-day than videos whose thumbnail does not, and does the *number* of faces matter?

**Why it matters:** "Put a face on it" is the single most-repeated thumbnail rule in the creator economy (MrBeast, every thumbnail-coaching course). It is asserted constantly and almost never measured at scale with the channel-confound removed. A clean within-channel number either backs the folklore with a citable figure or punctures it. Both outcomes are headline-worthy and benchmark-filling: nobody has published a channel-controlled face→VPD effect.

**Why we can answer it:** We have hundreds of thousands of channels with per-video view snapshots and the canonical ORGANIC/VIDEO/public cohort plumbing (`apps/web-app/src/lib/avatar-relevance-rho.ts`). We can detect faces on every thumbnail (InsightFace SCRFD) and join to views-per-day at a scale no creator coach has. The within-channel design is the part only a dataset like ours can deliver.

**Question-selection checklist:**
- [x] On-brand (thumbnail performance, our core domain; needs our cohort + scale)
- [x] Citable (answer is a concrete "median X% more VPD" stat)
- [x] Defensible (framed as a within-channel association; no causal claim)
- [x] Counter-intuitive or benchmark-filling (channel-controlled face effect is unpublished)
- [x] Written down before peeking at outcome distributions (this commit; see prior-exposure caveat below)

**Prior-exposure caveat (load-bearing, see `protocol/03-preregistration.md`):** An internal research phase (Feb–Jun 2026) already computed face→VPD ρ on **three channels** (Dan Martell, Alex Hormozi, Tenicor): ρ ≈ +0.046 to +0.340. We are not blind. The git timestamp on this file proves we wrote the plan down first; it does **not** prove the hypothesis was unaffected by that prior look. Two defenses, both applied: (1) disclose the prior exposure in the methodology, and (2) report the headline from a whole-channel holdout the analysis never touches, and bar those three channels from the holdout (they sit on the exploration side).

## Study design (Phase 1)

### 1. Observational vs. experimental

Observational. Every finding is correlational by construction. Faces are a content choice the creator made; we observe the choice and the outcome, we randomize nothing. The within-channel design strengthens the association but does **not** make it causal (a creator who adds a face may also be changing topic, era, or effort simultaneously, see DAG §5).

### 2. Unit of analysis + clustering

**Unit:** video.

**Justification:** the claim is about a per-video thumbnail choice, so the row is the video. Channel is the cluster, not the unit. Mixing levels (e.g. correlating a channel's *share* of face-thumbnails with its *mean* VPD) is how Simpson's paradox enters; we hold the analysis at the video level and let channel enter as a fixed effect.

**Clustering:** videos within a channel are not independent (shared creator, audience, niche, cadence, subscriber base). Treating ~8.7M videos as independent rows inflates effective N and makes every CI a fiction (design effect ≈ 1 + (m−1)·ICC; at m≈50, ICC 0.3 → CIs ~4× too narrow). CIs account for this via **per-channel-then-aggregate** as the lead, plus **cluster-robust SEs (cov_type='cluster', groups=channel_id)** and a **cluster bootstrap resampling channels** as cross-checks. The resampling unit is always the channel, never the video. (See `protocol/02-statistical-standards.md` § Non-independence.) A **MixedLM** (channel random intercept) is reported as a fourth cross-check, it partial-pools the noisy small-switcher channels that raw FE weights fully, and lets us describe between-channel variance (feeds the per-niche heterogeneity reporting in §7).

**Channel control:** channel enters as a **fixed effect**. Channel FE absorbs every stable channel-level confounder (size, niche, audience, production quality) automatically and pre-empts "it's just big channels." The pooled cross-channel contrast is reported only as a robustness comparison, never as the headline.

**The estimand, name who it is about (the "switcher" effect).** Channel FE works by subtracting each channel's own mean, so a channel whose `has_face` never varies (always-face or never-face) has zero within-channel variance in the predictor and contributes **nothing** to the coefficient. The within-channel face effect is therefore a variance-weighted average **over the subpopulation of channels that vary `has_face`, the "switchers."** It does **not** describe always-face or never-face channels. This is a real external-validity boundary, not a technicality: switchers are plausibly mid-size, multi-format, experimenting creators, systematically unlike a faceless-compilation channel (which contributes zero rows yet is exactly the audience asking "should I start using faces?"). We do not hide this, we name it in the headline (§5, §3-wording) and **quantify the switcher subpopulation as a pre-registered, metadata-only output**: the fraction of qualifying channels that are switcher / always-face / never-face, and the size + niche distribution of switchers vs. the dropped channels. (Counts of qualifying videos/channels only, does not touch the VPD distribution.)

### 3. Outcome metric

**Metric:** views-per-day = latest `youtube.VideoSnapshot.total_views` / days since `youtube.Video.published_at` (the canonical LATERAL-latest pattern from `avatar-relevance-rho.ts`).

**Skew handling:** VPD is dominated by a handful of viral videos; a mean is a lie. We work in **log space** and report **medians/deciles**, never raw means. Effect sizes are reported as median-ratio (back-transformed) percentage differences. Because the headline is a median contrast, the primary spec uses a **rank-based contrast in linear VPD space** (which sidesteps the log-floor entirely); log-space is the secondary form.

**Zero/low-view handling (locked in pre-reg, not neutral plumbing).** log10(VPD) is undefined at 0 views, and the floor rule can bias the contrast if no-face videos are disproportionately the near-zero duds. The 90-day min-age makes true 0-view videos rare. Rule (candidate, locked in pre-reg): **drop videos below a small view floor and report the count of drops split by `has_face`**, an asymmetry there is itself a finding, not a nuisance. The rank-based primary contrast is robust to the exact floor; a `log10(views+1)` sensitivity is reported to show the headline doesn't move.

**Known limitation:** VPD normalizes for age but is dominated by early-life spikes and reflects total lifetime views, not watch-time or retention. It also can't see videos that were deleted/privated (survivorship, stated in methodology). A face may lift the *click* (CTR) without lifting retention; VPD can't separate those. Acknowledged in the report.

**VPD-age × face-trend confound (load-bearing, drives the primary spec choice in §5).** VPD = lifetime views / age, so a younger video sits closer to its early-life spike and reads higher VPD for reasons unrelated to faces. "Put a face on it" is a *rising* trend, so within a channel, face videos skew **more recent** → mechanically higher VPD. This is a within-channel time confound. It is the second reason (with §5's bundled-choices) that the **same-period restriction is the primary spec**, not a robustness add-on. Diagnostic: report mean publish date of face vs. no-face videos per channel; if face videos are systematically months newer, the reader must see it.

### 4. Sampling & inclusion/exclusion

Every filter is a bias decision. We reuse the canonical 7-filter cohort (`avatar-relevance-rho.ts`) plus study-specific rules:

| Filter | Rule | Rationale |
|---|---|---|
| Traffic type | `traffic_type = 'ORGANIC'` | Excludes ad/notification/external traffic, those aren't "did the thumbnail earn the click." Omitting ORGANIC roughly halves any thumbnail signal. |
| Content type | `content_type = 'VIDEO'` (long-form) | Shorts have a different thumbnail surface (often none) and a different velocity regime. |
| Duration floor (anti-Shorts) | drop videos with duration ≤ 3 min **regardless of `content_type` label** | `content_type` is fuzzy and can be stale/NULL (sync history). A misclassified Short has no real thumbnail surface and corrupts both the face signal and the velocity regime. Belt-and-suspenders; count of removed rows reported. Shorts are NOT analyzed separately in this study (leaving that door open is a forking path); a Shorts study is a separate pre-registration. |
| Privacy | `privacy_status = 'public'` | Non-public videos aren't audience-facing. |
| Recency | `published_at >= NOW() - INTERVAL '5 years'` | VPD comparability; pre-2021 thumbnail/algorithm regime differs. |
| Visibility | `hidden IS NOT TRUE AND deleted_at IS NULL` | User-hidden / deleted videos aren't part of the live channel surface. |
| Min video age | `published_at <= NOW() - INTERVAL '90 days'` | So VPD has stabilized past the early-life spike. (Exact threshold locked in pre-reg; sensitivity at 30/180d.) |
| Thumbnail fetchable | thumbnail URL returns an image (not 404 / `status='dead'`) | A dead thumbnail yields no face signal; excluded and **counted** (survivorship disclosure). |
| Min videos per channel | channel must have ≥ 20 qualifying videos **AND** vary `has_face` (≥ a floor of both face and no-face videos, candidate ≥ 3 each) | Within-channel / FE estimands are only defined on channels that vary the predictor (the switcher subpopulation, see §2 estimand). At < 20 videos a "switcher" might have a single face video, giving a within-channel contrast of one observation, which is garbage and still gets variance-weighted in. Lock ≥ 20 (not ≥ 10), and require a minimum count on *each* side of the contrast. Exact N + per-side floor locked in pre-reg. |

**Resulting population:** ~<N> videos across ~<N> channels, **filled in from the holdout/exploration split at pre-registration time, computed on cohort metadata only (counts of qualifying videos/channels), not on the VPD distribution.**

### 5. Confounds, DAG

Headline relationship: `thumbnail has face → VPD`. Candidate covariates classified before choosing controls:

```
        channel size (subs) ─┐         niche/topic ─┐        temporal era ─┐
                             ▼                       ▼                      ▼
   has_face / n_faces ───────────────────────────────────────────────►  VPD
        │                                                                  ▲
        │ (creator's packaging style)                                      │
        ▼                                                                   │
      CTR  ───────────────────────────────────────────────────────────────┘   (mediator: on the path)
                                                                            
   recommendation-shelf placement  ◄── (common EFFECT of face-quality and VPD) ──►   (collider: never condition)
```

| Covariate | Role | Control it? |
|---|---|---|
| log(subscribers), channel size | confounder (big channels both use faces more *and* get more VPD) | yes, but **absorbed by channel FE** in the lead spec; entered explicitly only in the pooled robustness spec |
| niche / topic | confounder | yes, absorbed by channel FE (a channel is ~one niche); explicit niche control in pooled spec |
| temporal era | confounder (face norms + algorithm both drift) | yes, control via publish-year; within-channel still needs it because a channel's face-habit can correlate with its growth era |
| video length | possible confounder of packaging style | sensitivity covariate; report with/without |
| CTR (click-through rate) | **mediator**, a face plausibly works *through* CTR | **do not control** in the headline. "Holding CTR constant, faces don't matter" is true and useless. CTR may appear in a separate mechanism-decomposition section, labeled as such. |
| recommendation-shelf placement | **collider** (common effect) | **never control**, conditioning manufactures spurious correlation |
| topic/title sentiment | possible confounder (creators pair faces with reaction-y titles) | acknowledged as residual confound the within-channel design does **not** fully remove; stated as a limitation |

Big Three defaults: `log(subscribers)`, niche, temporal era, the first two are absorbed by channel FE in the lead spec. **Lead the headline with the within-channel (fixed-effects) version.** Report simple (pooled) vs. FE-adjusted side by side; if a control swings the estimate, that swing is information.

**The bundled-choices confound, the single most obvious debunk vector, tightened into the primary spec (not just disclosed).** Channel FE removes *stable* channel traits but is blind to *time-varying within-channel* choices correlated with both the face decision and VPD: topic, title style, era, effort. A thumbnail coach's one-line critique, *"creators put faces on reaction/personal videos and plain text on tutorials; you measured topic, not faces"*, has no answer from FE alone. So the **primary spec is not bare channel FE; it is within-channel + same-period**:

- **Primary spec:** compare face vs. no-face videos **from the same channel published in the same window** (publish-quarter fixed effect nested within channel, or a ±90-day same-channel matching). This holds the channel's era/algorithm regime roughly fixed and directly defuses the VPD-age × face-trend confound (§3). This is the headline number.
- **Headline-supporting robustness:** re-run **within (channel × format)** cells using `format_label` (HIT-541) and/or per-channel topic clusters. If the face effect survives holding format constant, "it's just topic" is largely defused; if it collapses, *that* is the finding and we report it.
- **Within-channel covariate sensitivity (required outputs, not optional):** report the face coefficient with and without publish-year and `log(duration)`.
- **Placebo / negative control (N3, strongest cheap defense against this confound):** run the *identical* within-channel pipeline on a thumbnail feature with no plausible causal path to VPD but correlated with the same bundled choices (candidate: "dominant color is blue" or an image-saturation bucket). If the placebo shows the same lift as faces, we are measuring the bundled-choices confound in disguise, and we say so. If faces clearly beat the placebo, the bundle critique weakens. Pre-registered.

**Defensible headline wording (locked, encodes the §2 estimand + this confound, do NOT drop the qualifiers when the number lands clean):**

> *"Among channels that use both face and no-face thumbnails, comparing videos from the same channel published in the same period, those with a face have a median X% higher views-per-day. This is an association, not a controlled test: creators may bundle faces with other choices (topic, title) we cannot fully separate."*

The bare "videos with a face do better within a channel" is forbidden as a headline, it over-generalizes from switchers and ignores within-channel time-varying confounds.

### 6. Locked holdout (by channel)

**Holdout rule:** hold out **20% of qualifying channels** by a deterministic hash of `channel_id` (e.g. `hash(channel_id) mod 5 == 0`), locked before any exploration. All EDA, detector tuning, spec-searching, and robustness exploration happen on the other 80%. The headline number is computed once on the holdout and reported.

**Why by channel, not by video:** a random-video split leaks channel-level signal across train/test (the same channel would appear on both sides, and channel identity is most of the variance). The split must be by the independent unit, the channel.

**Prior-exposure exclusion:** the three previously-analyzed channels (Dan Martell, Alex Hormozi, Tenicor) are **forced onto the exploration side** and may never enter the holdout, because we have already seen their face→VPD numbers. Encoded as an explicit exclusion in the split function.

**Faces is a GLOBAL feature** (one relationship across channels, not a per-channel-calibrated score), so the holdout unit is whole channels, the standard case in `protocol/00-pipeline.md` Phase 1, not the avatar-style within-channel-video holdout.

**Committed before exploration:** <commit hash of this file + the pre-registration>.

### 7. The `n_faces` count analysis (decompose presence from intensity)

Count is a *secondary* claim and is far more exposed to confounds than presence, so it gets its own pre-registered plan (per `protocol/00-pipeline.md`'s "all-bin curve, not extremes" rule):

- **Decompose into presence + intensity.** Presence (`has_face`: 0 vs ≥1) is the *primary* claim and carries the large 0→1 effect. Conditional-on-presence count (1 vs 2 vs 3 vs 4+, **among face videos only**) is the *secondary* claim. Keeping them separate stops the big 0→1 jump from swamping and hiding the 1→many curve. Separate hypotheses, separate practical thresholds (§8).
- **Pre-registered binning by DISTINCT-CHANNEL count, before seeing the curve.** Candidate bins `{1, 2, 3, 4+}` (presence handled separately), **collapsing the top bin upward until each retained bin contains ≥ K distinct channels AND ≥ M videos** (K, M locked in §8). The raw "5+" bin is a tiny, channel-concentrated tail; the smallest bins have the most extreme medians by pure variance arithmetic (little-extremes), which would manufacture a fake "more faces = more/fewer views" headline. Binning rule is locked, not chosen after the curve.
- **Report absolute median VPD per bin with a channel-cluster-bootstrap CI**, each bin vs. the 1-face reference. High-count videos cluster in few channels, so the cluster bootstrap (not a naive CI) is mandatory and the 4+ CI will be honestly wide.
- **Pre-register the shape hypothesis + a monotone-trend test** (Jonckheere-Terpstra, the ordinal-predictor trend test) rather than cherry-picking a top-vs-bottom contrast. The headline is the *shape of the curve*, not "5+ beats 1."
- **Count is format-confounded on steroids:** 3+ faces ≈ podcast/panel/collab/reaction. Within a channel, 1→4 faces usually means a different video *type*. So the count curve's **primary spec is within (channel × format)** (§5's M2b restriction), or it is explicitly flagged format-confounded. The detector's count-error structure (§ detector gate) must be checked for undercount correlated with content type.

### 8. Effect sizes, practical-significance thresholds, and multiple-comparisons accounting

At N in the millions everything is "significant," so the thresholds *are* the study (`protocol/02-statistical-standards.md`). Locked candidates (finalized in pre-reg):

- **Presence practical-significance floor:** a within-channel median VPD lift of **≥ 10%** to call the face effect "headline-worthy." Below that it is "present but trivial", a face moving VPD < 10% is not "put a face on it" advice, it is noise dressed up.
- **Count per-step floor:** each additional-face step must move median VPD by **≥ 5%** to count as a real step.
- **Minimum cell counts (distinct channels, the independent unit, not videos):** presence contrast, channel ≥ 20 videos and ≥ 3 per side (§4). Per `n_faces` bin, **≥ 30 distinct channels** and ≥ M videos so the cluster bootstrap has something to resample.
- **Detector validation:** within-VPD-decile labeled counts (see detector gate).
- **Multiple-comparisons / forking-paths accounting.** Confirmatory & FDR-exempt: (1) presence effect, (2) count-curve shape, **two** primary tests, each with one uniquely pre-registered spec (within-channel + same-period, on the holdout). Everything else, min-age 30/90/180, format restriction on/off, time-window on/off, duration covariate, niche & subscriber-band subgroups, the count-bin collapse, is **sensitivity/robustness whose job is to show the headline does not move**, never to find a bigger number. Rule: *headline holds if it stays above threshold and same sign across all sensitivities* (`protocol/00-pipeline.md` Phase 3 gate). Subgroup analyses carry **BH-FDR at q = 0.10** and are labeled exploratory/hypothesis-generating. The lab-wide test registry records every spec tried (the file-drawer defense). The winner's curse is already defused by the channel holdout **provided the primary spec is fixed before the holdout is touched**, which the pre-reg + public-push gate enforces.

### 9. Required base-rate pairing (chart rule, easy to forget)

Per `protocol/02-statistical-standards.md`: any "% of top-decile-VPD videos use faces" chart **ships the paired "% of all videos use faces" bar in the same chart.** The headline never states "N% of top videos have faces" without "vs. M% of all videos." Pre-registered.

## Detector-validation gate (study-specific, before any face→VPD number)

The face signal is a **feature we build**, so a biased detector silently confounds every downstream number. The dangerous failure is **not** poor marginal accuracy, random misses just add noise and *attenuate* the effect toward zero (conservative, fine). The killer is **detector error correlated with VPD**: if SCRFD reliably misses stylized/illustrated/tiny/occluded faces, and those cluster in one VPD tail, a true-face video gets mislabeled no-face *more often when it's high-VPD*, biasing the contrast in a direction we cannot sign a priori. A 200-sample marginal recall of 0.93 says **nothing** about whether the 7% of misses are flat across VPD or concentrated in a tail. So the gate measures the differential, not just the marginal.

Before computing any face→VPD statistic:

1. Run InsightFace SCRFD over the cohort thumbnails, producing `has_face`, `n_faces` (and, unused for now, `face_area_frac`, `face_xcenter`).
2. **Two labeled strata, both drawn from the EXPLORATION side only** (never the holdout):
   - **(a) VPD-decile-stratified sample.** Hand-label enough thumbnails *per VPD decile* to estimate recall within decile with a usable CI (random 200 gives ~7 false-negatives total, useless for characterizing the miss distribution). Decile assignment uses exploration-side VPD; it does not touch the holdout outcome.
   - **(b) Hard-style over-sample.** Deliberately over-sample illustrated/anime/occluded/tiny-face thumbnails, the cases SCRFD is suspected to miss and where random sampling yields almost no labels, and measure recall *on those styles* plus their VPD distribution on the exploration side.
3. Report: **precision/recall/F1 for `has_face` overall AND recall within each VPD decile**; **`n_faces` exact-match + ±1 accuracy AND whether undercount is correlated with content type / VPD** (a 5-face podcast thumbnail detected as 2 distorts the count curve).
4. **Pass/fail gate (pre-registered):**
   - marginal `has_face` precision/recall ≥ floor (candidate 0.90), AND
   - **recall does NOT trend with VPD decile** beyond a declared tolerance (this is what licenses the "non-differential → conservative" argument and is the load-bearing check), AND
   - misses do not concentrate in a single hard-style that itself sits in a VPD tail.
   - If any fails: recalibrate the confidence threshold, or **re-scope** to channels/niches where the detector is flat, before any outcome number.

This gate is the face-study analog of the leakage audit: faces can't leak (untrained, content-derived, `protocol/02-statistical-standards.md`), but a VPD-correlated detector miss is the equivalent silent killer, and marginal accuracy will not catch it.

### 10. Sampling frame + niche heterogeneity (external-validity honesty)

- **State the sampling frame concretely** (`02-standards` requires more than "not a random sample"): our channels entered via the ingest / prospecting / onboarding funnel, skewing business/creator-economy, English, mid-to-large. The report ships the channel size + niche distribution so the reader can bound generalization. Pre-registered as a metadata-only output.
- **Report per-niche heterogeneity as a feature, not a single number.** The within-channel face effect almost certainly differs by niche (stronger for personality-driven, weaker for ambient/music/compilation). Report the **distribution of per-niche within-channel effects** (median + IQR across niches), which is more honest, more citable ("faces lift VPD in X of Y niches; strongest in Z"), and directly addresses the §2 switcher-generalizability concern by showing *where* the effect lives.

### 11. Data release (de-identified, ToS-compliant)

Per the lab-wide rule in `protocol/03-preregistration.md` § "Data release & the YouTube API Terms of Service":

- **We release a de-identified, methods-reproduction dataset** (`dataset/`) alongside the binned aggregates (`aggregates/`). Columns: `video_hash, channel_hash, has_face, n_faces, vpd, publish_quarter, niche`. IDs are **HMAC-SHA256 hashed with a salt we never publish**, so the channel-clustering structure survives for replicators (which rows share a channel) while the YouTube IDs do not (one-way, not rainbow-tableable).
- **Why not raw rows / real IDs:** the YouTube API Developer Policies prohibit publishing API Data keyed to resource IDs with derived columns (III.E.4.h derived-data; III.E.2 cross-content-owner aggregation). Removing the IDs takes the row out of that category. Verified June 2026.
- **Honest framing:** the dataset reproduces our **statistics**, not our **measurement**. A replicator can re-run the within-channel contrast, the clustering, and the bootstrap and catch a coding or specification error; they cannot re-fetch the thumbnail or the view count to check our `has_face` labels or `vpd` values. The measurement defense is the detector-validation gate, not the dataset. This is stated in the dataset README.
- **Re-identification is not a real risk:** `vpd` is a point-in-time snapshot (the exact views at capture), which is unrepeatable, so value-join re-identification from someone's own YouTube copy does not work. Noted in the README rather than perturbing the data.
- [ ] **Final legal glance:** data-release reviewed against the current API ToS before the publish push (carried on the publish checklist; the ToS can change).

## Sign-off

- [x] Question on-brand / citable / defensible / benchmark-filling, written down with prior-exposure disclosed
- [x] Unit (video) + clustering (channel; per-channel-aggregate + cluster-robust + cluster-bootstrap + MixedLM) named
- [x] **Estimand named: this is a "switcher" effect (channels that vary `has_face`); switcher/always/never split is a pre-registered metadata output**
- [x] Outcome (VPD, rank-based primary + log secondary, medians) + zero-view rule + VPD-age×face-trend confound named
- [x] Filters (canonical 7 + min-age + duration-floor anti-Shorts + thumbnail-fetchable + ≥20-videos-vary-has_face) with rationale
- [x] DAG drawn; CTR=mediator, shelf=collider; **bundled-choices confound tightened into the PRIMARY spec (within-channel + same-period), not just disclosed; placebo control pre-registered**
- [x] `n_faces` analysis plan: presence/intensity decomposition, distinct-channel binning, monotone-trend test, format-confound handling
- [x] Practical-significance thresholds (presence ≥10%, count step ≥5%), distinct-channel cell floors, FDR + forking-paths accounting locked
- [x] Required base-rate pairing on every "% of top videos" chart
- [x] Holdout locked by channel, prior-exposure channels excluded from it
- [x] Detector-validation gate: **VPD-decile-stratified recall + hard-style over-sample; gate on recall-not-trending-with-VPD**, before any outcome number
- [x] Sampling frame stated concretely + per-niche heterogeneity reported
- [ ] → ready to write the pre-registration (`preregistration.md`), committed in monorepo AND pushed/tagged to the public study repo before touching the VPD distribution
