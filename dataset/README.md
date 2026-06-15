# De-identified dataset: Faces in Thumbnails vs. Views

This is a **methods-reproduction** dataset, not a measurement-verification one. It lets a
replicator re-run our statistics (the within-channel contrast, the channel clustering, the
bootstrap) and catch a coding or specification error. It does **not** let anyone re-verify our
face labels or view counts, because the real YouTube identifiers and thumbnails are not in it.
The dataset proves the *method*; the *measurement* is defended by the detector-validation gate
described in the methodology, not by this file.

## File

`thumbnail_faces_vpd_deidentified.csv`: one row per qualifying video.

| Column | Meaning |
|---|---|
| `channel_hash` | One-way keyed hash of the channel id (see "De-identification"). Rows sharing a channel share this value: the channel-clustering structure is preserved. |
| `video_hash` | One-way keyed hash of the video id. |
| `face_present` | 1 if the thumbnail has a face whose box is ≥ 2% of the frame (the primary threshold), else 0. |
| `n_faces` | Number of faces clearing the 2% size threshold. |
| `largest_face_area_pct` | The largest face's bounding-box area, as a percent of the thumbnail (0 if no face). Lets you re-run the size-threshold curve. |
| `views` | Total views at the single capture time. |
| `age_days` | Days between publish and the view capture. |
| `views_per_day` | `views / age_days` (the originally pre-registered outcome; provided for completeness: the headline uses age-controlled log(views), which is the same model, see methodology). |
| `publish_month` | Publish year-month (`YYYY-MM`). |
| `view_capture_date` | The date the view count was captured (almost the entire cohort falls in a single two-day window in June 2026). |
| `holdout` | 1 if the row is in the held-out 20% of channels (the headline number is computed on these), 0 if exploration. |

## De-identification

`channel_hash` and `video_hash` are `HMAC-SHA256(secret_salt, id)`, truncated, with a secret
salt we generated and **do not publish**. (A plain hash of a YouTube id would be reversible,
since the ids are short and enumerable, so we key the hash with an unpublished salt: it's stable, so
which-rows-share-a-channel survives for replicators, but it isn't reversible back to a real id.)

No raw YouTube data (real ids, titles, descriptions, thumbnails) is in this file. That is the
point of the de-identification: YouTube's API Developer Policies don't allow republishing API
data keyed to real resource ids. With the ids hashed and the raw fields gone, each row is a
point in a distribution rather than "the view count *for video X*": the same category as the
published aggregate tables.

## Suggested citation

> Hitfactor (2026). *Do Thumbnail Faces Get More Views? A Within-Channel Study of 1.25M YouTube
> Videos.* hitfactorapp.com/labs.
