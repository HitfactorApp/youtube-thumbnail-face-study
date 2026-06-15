# Do Thumbnail Faces Get More Views? What 1.25M Videos Show

"Put a face on the thumbnail" is among the most-repeated rules in online video. We tested it on
1,253,887 videos from 16,737 English-language business and creator channels, comparing each
channel's face videos against its own no-face videos. Compared with a channel's own no-face videos,
its face videos get about **6% fewer views, not more.** The effect is small, and it is a
correlation rather than proof, but it runs opposite to the advice, and it held on a separate set of
channels that was not used while building the analysis.

## What we did

Every thumbnail was run through a face-detection model, checked by hand against 1,100 labeled
thumbnails. Each channel's face videos were then compared against its own no-face videos at the
same age. Comparing a channel with itself is the central design choice: it removes channel size,
niche, and audience, so the result cannot be explained by "larger channels use faces more often."
The full method is in [`methodology.md`](./methodology.md); the analysis plan was registered and
timestamped before any view count was queried.

## Key findings

1. **A face is associated with about 6% fewer within-channel views.** Held-out estimate **−6.4%**
   (95% CI −9.3% to −3.3%); pre-registered exploration set −6.8%. The interval excludes zero, so
   the effect is real, but it is **below the 10% threshold set in advance** as the bar for a
   practically meaningful effect. Real, but small.

2. **The cross-channel comparison points the other way.** Compared across all channels rather than
   within each one, face videos look slightly better (about +3% on median views per day). That
   reverses when each channel is compared with itself, because larger, higher-view channels use
   faces more often. The cross-channel number largely reflects channel size, not the face itself.
   This is a Simpson's reversal, and it is the reason a within-channel design is necessary.

3. **More faces did not mean more views.** Once a thumbnail has one face, a second or third adds no
   measurable views; the estimates are flat to slightly negative. The multi-face groups are small,
   and the detector misses roughly half of crowded thumbnails, so the reliable conclusion is the
   absence of an upward trend, not the precise values.

4. **The result does not depend on how "a face" is defined.** Requiring the face to fill 0.5%, 1%,
   2%, or 4% of the thumbnail leaves every cutoff negative (−10% at the loosest, −5% at the
   strictest); none reach zero.

5. **The effect describes the typical video, not a few viral hits.** Capping the most extreme 1% of
   view counts, or dropping the largest 1% of channels, moves the effect very little (about −6%). It
   is not an artifact of outliers or of a handful of large channels.

6. **Short videos show a larger negative.** On videos over three minutes the gap is about −5%. On
   short ones (three minutes or less, still regular uploads, not Shorts) it is about −16%, roughly
   three times as steep, and that ratio repeated on both halves of the study. Why short videos
   differ is beyond what this data can determine, so it is flagged for a future study rather than
   explained here.

## Methodology (read this before the findings)

**What we analyzed.** 1,253,887 public, organic, long-form videos from 16,737 channels, each with
at least 20 qualifying videos. Two locked filters (a 10-view floor and a 90-day age minimum, so
views have settled) leave **1,189,217 videos across 16,705 channels**, and that frame drives every
number here, every aggregate table, and the released dataset. The channels are English-language
business and creator-economy channels from our own dataset, not a random sample of YouTube (see
Limitations).

**Unit and clustering.** The unit is the video, but videos in the same channel are not independent,
so every confidence interval resamples whole **channels**, never videos. Treating 1.25M videos as
independent would make the intervals several times too narrow.

**The comparison.** Each channel against itself (channel fixed effects) plus a control for video
age, on the log of views. We lead with the within-channel number because it absorbs every stable
channel trait automatically and so cannot be dismissed as a channel-size effect.

**The outcome and its limits.** Views captured at one point in time, age-controlled. We cannot
observe watch-time, and we cannot observe videos that were deleted or made private (survivorship);
the visible attrition was even across face and no-face videos, so it does not explain the result.
We work in medians and log space because views are dominated by viral outliers.

**Statistical stance.** At more than a million videos a p-value is near zero for any real effect, so
we report effect sizes and channel-clustered intervals against a ±10% practical-significance bar set
in advance. Every relationship here is correlational; the data is observational and nothing was
randomized.

**Prior exposure.** We had examined this relationship before, on a small number of channels and
limited data; we did not know the answer or the effect size. The protection is the held-out set of
channels, and those prior channels were forced out of it.

## Findings in detail

### A face is associated with slightly fewer within-channel views

For the same channel, its face-thumbnail videos earn a median of about 6% fewer views than its
no-face videos of the same age (held-out −6.4%, 95% CI −9.3% to −3.3%). Real, but below the 10%
bar. The accurate reading is not "faces reduce views." It is that the common claim that faces
*increase* views does not hold up within a channel at scale, and if anything the sign is slightly
negative.

**Takeaway:** Within a channel, a face on the thumbnail is associated with about 6% fewer views,
the opposite of "put a face on it," though the effect is small.

### The cross-channel comparison reverses the result

Across channels, face videos look slightly better (about +3% on median views per day). Within
channels, they look slightly worse (about −6%). The two measure different things. The positive
cross-channel number mainly reflects that larger, higher-view channels use faces more often, not
that a face earns a given channel more views. A raw "videos with faces get more views" figure is
the version with channel size left in.

**Takeaway:** "Videos with faces get more views" is a between-channel artifact; compared within a
channel, the sign reverses.

### Face count shows no benefit beyond one

Among thumbnails that already have a face, one versus two versus three-or-more shows no upward
trend, only flat to slightly negative estimates. Adding faces beyond the first does not add views.

**Takeaway:** Beyond a single face, additional faces show no view benefit.

## Big picture

1. **"Put a face on it" does not hold up within a channel,** and the cross-channel evidence usually
   cited for it is a confound. At best a face is view-neutral for a given channel; in this data it
   is associated with a small decline.
2. **The effect is small (about 6%) and correlational,** so the appropriate response is not to
   remove every face. It is to stop treating a face as a guaranteed gain and to A/B test it on your
   own channel, which is the test this study cannot run for you.
3. **Short videos behave differently** (about a 3x steeper negative), an open question worth its own
   study.

## Limitations

- **Correlational, not causal.** A face is bundled with a topic, a title, and a full packaging
  choice that cannot be fully separated. "Associated with," never "causes."
- **These channels are not all of YouTube.** English, business/creator-economy, mid-to-large, from
  our own funnel. The finding may not transfer to other segments.
- **Views, not watch-time,** captured once; deleted and private videos are not observable.
- **"Face" means what the detector recognizes** (cartoons and illustrations included), not strictly
  a photographed human.
- **A correction we made.** Because the cohort was measured on a single clock, video age leaked
  into a raw views-per-day comparison. The headline controls for age explicitly, which removes the
  artifact. An earlier draft mis-stated this; the corrected method is documented.

## Credits & disclosures

- **Data:** Hitfactor's proprietary dataset of YouTube channels and videos. Face detection by a
  standard open model; what it measures is described above, the engineering is not published.
- **Conflicts:** Hitfactor builds tools for video teams; this study was pre-registered to fix the
  analysis before the outcome was seen.
- **Replicate it:** the binned tables behind every chart are in [`aggregates/`](./aggregates), and
  a de-identified row dataset (hashed ids, so the channel structure survives but no raw YouTube
  data is republished) is in [`dataset/`](./dataset). See the dataset README for what it does and
  does not let you verify.
- **Suggested citation:** Hitfactor (2026). *Do Thumbnail Faces Get More Views? A Within-Channel
  Study of 1.25M YouTube Videos.* hitfactorapp.com/labs.
