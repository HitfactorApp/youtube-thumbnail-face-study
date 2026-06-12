# Do Faces in YouTube Thumbnails Drive Views? — Replication Package

A [Hitfactor Labs](https://hitfactorapp.com) study on whether thumbnails with a human face (and more faces) correlate with higher views-per-day, measured **within the same channel** so the result is not just "big channels use faces."

This repository is the public **replication package** for the study. It exists so anyone can audit the design, check that it was pre-registered before we looked at outcomes, and re-derive the published charts from the released aggregate tables.

## What's here

| File / dir | What it is | When published |
|---|---|---|
| `design-spec.md` | The study design: question, unit of analysis, clustering, confounders (DAG), the locked holdout, and the detector-validation gate. | At pre-registration, **before any outcome data was analyzed.** |
| `preregistration.md` | The pre-registered analysis plan: hypotheses, exact statistical methods, outlier rule, practical-significance thresholds. Committed and tagged before the first query touching views. | At pre-registration. |
| `aggregates/` | The binned / decile tables behind every chart in the published report. The only data artifact released. | At publication. |
| `report.md` | The written study (prose + key takeaways), mirroring the interactive page on hitfactorapp.com. | At publication. |
| `methodology.md` | Full methodology and disclosures. | At publication. |

## The pre-registration timestamp

The `v0-preregistration` git **tag** marks the commit of `design-spec.md` + `preregistration.md` that was published **before any view/views-per-day data was queried.** That tag is the audit trail: it is what lets a skeptic verify the analysis plan was fixed in advance, not reverse-engineered to fit a result we'd already seen. (See the "prior exposure" disclosure in `design-spec.md` for the one honest caveat: a small internal exploration on three channels predates this study; those channels are excluded from the held-out test set.)

## What is NOT here (and why)

- **Raw video rows.** Per-video views, titles, and channel identities stay private. We release the aggregate tables a chart is built from, not the underlying dataset.
- **The face detector and feature internals.** We describe *what* is measured (face presence and count, via a standard face-detection model) and disclose its validated accuracy, but the production feature code is proprietary.

This is the SparkToro-style balance: enough to re-derive every chart from the published aggregates, while keeping the raw data and the feature engineering in-house.

## How to replicate

Once published, each chart in `report.md` cites a table in `aggregates/`. The tables are plain CSV; re-plotting them reproduces the figures exactly. The methodology + pre-registration together specify every filter, transform, and statistical test, so an independent analyst with comparable data can re-run the full pipeline.

## Citation

> Hitfactor (2026). *Do Faces in YouTube Thumbnails Drive Views?* hitfactorapp.com/labs/thumbnail-faces
