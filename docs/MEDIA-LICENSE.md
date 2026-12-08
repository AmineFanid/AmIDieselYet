# Exercise Data & Media Licensing

**Status:** open — blocks public distribution only, not development.
**Last reviewed:** 2026-09-08

---

## Summary

The exercise dataset currently targeted for import,
[`hasaneyldrm/exercises-dataset`](https://github.com/hasaneyldrm/exercises-dataset),
carries licence terms that are internally inconsistent and, on the stricter reading,
prohibit use in a distributed application. The dataset is therefore treated as replaceable,
and the application is built so that replacing it costs a re-seed rather than a data
migration.

## The inconsistency

| Source | Terms stated |
|---|---|
| `LICENSE` | MIT, covering *"code, tooling, dataset structure, and instruction text."* |
| `LICENSE`, media clause | *"Exercise media (images & GIFs) is © Gym visual and redistributed here with permission, at 180×180 resolution."* Attribution must be preserved; *"Reuse is governed by Gym visual's Terms & Conditions; obtain your own license there before reusing the media."* |
| `README.md` | *"This project is for educational and non-commercial purposes only. You may use this dataset for personal projects, research, and learning. You may not use this dataset or its media for any commercial application or product."* |

The README is both broader and stricter than the LICENSE file: it restricts the dataset
itself rather than only the media, and it restricts use in a product rather than only
redistribution.

Where licence terms conflict, this project assumes the stricter reading. Separately, the
"redistributed with permission" clause grants permission to that repository, not onward to
downstream consumers.

*This is a cautious engineering reading, not a legal opinion. Anything with real
distribution or revenue attached warrants qualified advice.*

## Assessment by scenario

| Scenario | Assessment |
|---|---|
| Local use on a personal device | Permitted explicitly. |
| Open-source project, not distributed as an application | Within "personal projects, research, and learning." Attribution retained regardless. |
| Screenshots or recordings in project documentation | Acceptable with attribution visible. |
| Published free to an app store | Risky. A free application is arguably still a product. |
| Published with any monetisation | Outside the stated terms. |
| Bundling the media files into an application binary | Redistribution of third-party media. Not permitted. |

## Architectural mitigation

`DECISIONS.md` ADR-0005 records the corresponding design decision. In summary:

- Vendor metadata lives in a `catalog_exercises` table treated as a disposable cache.
- Application-owned exercise identity lives in `exercises`, keyed by a locally generated
  UUID, with an optional pointer to a vendor record.
- All user-generated data references the UUID, never a vendor identifier.
- Loading is abstracted behind an `ExerciseCatalogProvider` interface with more than one
  implementation, so the interface is validated against real variation rather than a single
  dataset's shape.

Consequence: switching datasets deletes and re-seeds the catalog table and re-links
pointers. No row of training history is modified.

## Candidate replacements

| Dataset | Licence | Approx. size | Media | Notes |
|---|---|---|---|---|
| [`yuhonas/free-exercise-db`](https://github.com/yuhonas/free-exercise-db) | Unlicense (public domain) | ~800 | Static photographs | Unencumbered. Primary replacement candidate and the second provider implementation. |
| [wger](https://github.com/wger-project/wger) | Software AGPL-3.0; exercise data CC-BY-SA 4.0 | ~1000+ | Community-contributed, mixed provenance | Share-alike: attribution required and derivative data must be licensed alike. Image provenance varies and needs checking per record. |
| ExerciseDB (commercial API) | Paid licence | ~1300 | Animated GIFs | Same underlying media, properly licensed. Recurring cost. |
| Direct licence from [gymvisual.com](https://gymvisual.com/) | Commercial | — | Animated GIFs | The route the dataset's own LICENSE directs users toward. |
| No media | n/a | — | none | Text instructions only. The application remains fully functional. |

## Standing constraints

- The `© Gym visual — https://gymvisual.com/` attribution is rendered adjacent to the media
  itself, not only in an about screen.
- Media files are referenced remotely and cached; they are never bundled into a build.
- Every media element degrades to a text fallback, so a provider exposing no media remains a
  valid configuration.
- The provider interface carries a `mediaLicense` flag, allowing a text-only mode to be
  selected by configuration rather than by code change.

## Open decision

Required before any public distribution, not before then:

1. Re-check the upstream repository's terms — the inconsistency may since have been resolved.
2. If distributing, either switch the default provider to `free-exercise-db` or obtain a
   commercial licence for the media.
3. Verify no vendor media is present in the build output.
