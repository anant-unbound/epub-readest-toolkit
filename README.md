# EPUB Readest Toolkit

Modular, test-backed Python automation toolchain powered by [`epub_core.py`](./epub_core.py) and layered profiles in [`profiles/`](./profiles/README.md).

## Core Shared Engine & Tests

- [`epub_core.py`](./epub_core.py): Single shared implementation for `GOV-04` immunity, `PRO-*` profile resolution + declarative [`profiles/book_overrides.json`](./profiles/book_overrides.json), primary author selection (`get_primary_author()`), `<book>_originals/` immutable backups, SHA-256 changelogs, `fast_content_hash`, Windows `MAX_PATH` checks, `lxml.etree` OPF manipulation (`<meta refines>`, primary `dc:identifier` lock, zero `ns0:`), W3C EPUBCheck 5.4.0 runner, `POLICY MAT-1` classifier, paragraph-aware typography + Unicode NFC, `COV-2` comparative image forensics, Real-ESRGAN `ILL-1` engine, selective `psutil` Readest termination, and dual-commit `library.json`.
- [`tests/test_policy_fixes.py`](./tests/test_policy_fixes.py): Isolated synthetic EPUB unit tests verifying every policy fix and W3C EPUBCheck `0` errors.
- [`tests/test_policy_contracts.py`](./tests/test_policy_contracts.py): Structural anti-drift contract tests enforcing `lxml.etree` over `xml.etree.ElementTree`, shared `epub_core` delegation (no duplicate helpers or unsafe Readest kills), valid `book_overrides.json` schema.

## Pipeline Stages (`01` → `22`)

| Script | Layer / ID | Purpose | Key Flags |
|---|---|---|---|
| [`01_organize_and_audit.py`](./01_organize_and_audit.py) | `LIB-01..02` | Audits EPUB mimetype, `lxml` OPF, `dc:identifier`, novella placement consistency, `&` folder naming, Windows `MAX_PATH >= 240` | `<dir>` |
| [`02_cover_and_aspect_ratio.py`](./02_cover_and_aspect_ratio.py) | `VIS-01..02` | Enforces `preserveAspectRatio="xMidYMid meet"`, `COV-1`/`COV-2` cover gates, `GOV-04` LN immunity | `<target>` `[--dry-run]` |
| [`03_toc_and_navigation.py`](./03_toc_and_navigation.py) | `STR-02` | Audits NCX/Nav & generates nested multi-volume `toc.ncx` and EPUB 3 `nav.xhtml` landmarks | `<target>` |
| [`04_backmatter_ad_cleanse.py`](./04_backmatter_ad_cleanse.py) | `MAT-1` | Preserves retail Keep-list (`About the Author`, plain-text `Also by` with unwrapped store links, last copyright page, `GOV-04` LNs); routes borderlines to `REVIEW_NEEDED.md`; atomically removes ads & orphan images across manifest/spine/guide/NCX/nav/ZIP | `<target>` `[--dry-run]` |
| [`05_epub3_popup_footnotes.py`](./05_epub3_popup_footnotes.py) | `TXT-01` | Adds `epub:type="noteref"`, `epub:type="footnote"`, and `role="doc-backlink"` for pop-up notes | `<target>` `[--dry-run]` |
| [`06_lossless_asset_diet.py`](./06_lossless_asset_diet.py) | `VIS-04` | **GOV-04 immune aware**; lossless PNG compression + `jpegtran` lossless JPEG optimization (`--allow-lossy` opt-in ONLY if source `Q >= 91`) + `VIS-04` idempotency stamp | `<target>` `[--dry-run]` `[--allow-lossy]` `[--unlock-immune]` `[--force]` |
| [`07_dark_mode_css_hygiene.py`](./07_dark_mode_css_hygiene.py) | `TXT-02..03` | Neutralizes hardcoded `#fff`/`#000` body styles cleanly while protecting `#000000` covers, titlepage, `<pre>`/`<code>`, callout boxes, and `@font-face`; strips `!important` font locks | `<target>` `[--normalize-px]` `[--dry-run]` |
| [`08_typographical_polish.py`](./08_typographical_polish.py) | `TXT-04` | Paragraph-aware smart quotes across `<i>`/`<em>`, leading `'em`/`'tis`/`'90s`, Unicode NFC, zero-width strip, `--scene-breaks` (`--profile-gated` reads `TXT-04_smart_quotes` for Fanfic/WebNovel/LOTM) | `<target>` `[--profile-gated]` `[--scene-breaks]` `[--force]` `[--dry-run]` |
| [`09_readest_sync_and_metadata.py`](./09_readest_sync_and_metadata.py) | `SYNC-01..03` | Targeted sync: `psutil` Readest kill, `fast_content_hash`, `wc/215` fallback-only pagination, merges `config.json` (preserving reading state), canonical `md5(groupName)[:7]` `groupId`, 32-char Readest `partialMD5(cover.png)` `coverHash`, dual-commit `library.json` + `.bak`, 512px `<hash>-<coverHash>.jpg` thumbs | `<epub...>` `[--dry-run]` `[--no-restart]` |
| [`backfill_readest_cover_hashes.py`](./backfill_readest_cover_hashes.py) | `SYNC-04` | Backfills legacy/16-char `coverHash` entries in `library.json` to Readest's 32-char `partialMD5(cover.png)` and builds missing `<hash>-<coverHash>.jpg` v1 thumbnails without touching `.epub`s or progress | `[--dry-run]` `[--clean-stale]` `[--no-restart]` |
| [`10_batch_library_enhancer.py`](./10_batch_library_enhancer.py) | `STR/TXT/VIS` | Consolidated `lxml` OPF `<meta refines>`, landmarks, aspect ratio lock, `BLANK-1` trailing blank-page cleanse, `TXT-06` inline tag space/contraction/em-dash polish, CSS hygiene (`GOV-04` protected) | `<target>` `[--book FILE]` `[--dry-run]` |
| [`11_physical_scrub_and_ad_purge.py`](./11_physical_scrub_and_ad_purge.py) | `MAT-1` | Unified physical ad/orphan scrub delegating to `04` + `epub_core` (`REVIEW_NEEDED.md` + `GOV-04` shield) | `<target>` `[--book FILE]` `[--dry-run]` |
| [`12_generate_catalog.py`](./12_generate_catalog.py) | `LIB-03` | Generates `library_catalog.json` & `BOOK_CATALOG.md` with `profile`, `gov04_immune`, `identifier`, `cleaner_policies` | `<target>` `[--dry-run]` |
| [`13_batch_ai_cover_enhancer.py`](./13_batch_ai_cover_enhancer.py) | `COV-1..2` | Tier B AI cover upscaler (uses external `realesrgan-ncnn-vulkan` when configured), strictly **opt-in only** (`--allow-ai`), outputs `COVER_REPORT.md` & `COVER_UNRESOLVED.md` | `<target>` `[--allow-ai]` `[--dry-run]` |
| [`14_restore_blurry_and_retail_covers.py`](./14_restore_blurry_and_retail_covers.py) | `COV-1..2` | Restores staged retail artwork using `COV-2` comparative quality guard (`<book>_originals/` backups) | `<target>` `[--covers-dir DIR]` `[--dry-run]` |
| [`15_enhance_all_remaining_covers.py`](./15_enhance_all_remaining_covers.py) | `COV-1..2` | Audits unresolved sub-HD covers and runs opt-in Tier B resolution helper | `<target>` `[--allow-ai]` `[--dry-run]` |
| [`18_standardize_all_covers.py`](./18_standardize_all_covers.py) | `VIS-02` | `lxml` OPF cover declaration + spine-0 `cover.xhtml` (`xMidYMid meet` on `#000000`, `properties="svg"` for EPUB 3) | `<target>` `[--dry-run]` |
| [`19_standards_polish_refiner.py`](./19_standards_polish_refiner.py) | `STR-01/03` | Zero-`ns0:` `lxml` OPF `<meta refines>` upgrade, `dc:identifier` lock, `[HYGIENE]` `data-amzn-*` strip, `--epubcheck` | `--book FILE` `[--epubcheck]` `[--dry-run]` |
| [`20_master_forensic_auditor.py`](./20_master_forensic_auditor.py) | `GOV/STR` | Separates external W3C EPUBCheck truth (`PASS/FAIL`) from internal policy lint & `[HYGIENE]` notes | `--book FILE` `[--skip-epubcheck]` `[--json]` |
| [`21_epubcheck_validator.py`](./21_epubcheck_validator.py) | `STR-01` | W3C EPUBCheck 5.4.0 validator wrapper (requires external `epubcheck.jar`) | `--book FILE` `[--json]` |
| [`22_illustration_hd_standardizer.py`](./22_illustration_hd_standardizer.py) | `ILL-1` | Step 1 read-only `ILLUSTRATION_AUDIT.csv`; Step 2 (`--apply`) verified replacement or denoised Real-ESRGAN gated by `>=1.5x` Laplacian sharpness + color delta + `GOV-04` immunity | `<target>` `[--audit-only]` `[--apply]` `[--unlock-immune]` |

## Master Runners, Sync & Utilities

- [`pipeline_master.py`](./pipeline_master.py): Executes layered `GOV -> STR -> TXT -> VIS -> LIB -> SYNC` pipeline (`--dry-run`, `--profile-gated` typography, `22 --audit-only`, full-collection `12_generate_catalog.py`, EPUBCheck-gated targeted `09` sync; `--full-sync` requires explicit flag).
- [`graduate_ai_playground_books.py`](./graduate_ai_playground_books.py): Two-phase `__AI_Playground__/` intake & per-book graduation (`--phase1` read-only triage excluding `PRO-FANFIC` from auto cover downloads + duplicate detection; Phase 2 `--book`/`--dry-run` runs `14` staged cover restore, `18`, `04`, `10` (`BLANK-1`/`TXT-06`), `07`, `05`, `08 --profile-gated`, `06` `GOV-04` guarded, `19`, `03`, `22 --audit-only`, `completeness_auditor`, `20`/W3C EPUBCheck, and optional `--sync` via `09`).
- [`fast_patch_readest.py`](./fast_patch_readest.py): Targeted `<2s` single-book fast patch into Readest (`--book`, `--cover`, `--dry-run`).
- [`sync_readest.py`](./sync_readest.py): Targeted EPUB/series sync by default (`--all --thumbs` only when explicitly requested).
- [`reset_group_progress.py`](./reset_group_progress.py): Safe group reading progress reset (`--bump-ms 300000` = +5 min default instead of 116-day cloud lock) + local `config.json` CFI cleanup.
- [`relaunch_clean.py`](./relaunch_clean.py): Selectively terminates Readest WebView2 only (`psutil`), purges caches + lockfile, and relaunches via `Readest_Runner`.
- [`manage_backups.py`](./manage_backups.py): Singular 3-file backup manager maintaining ONLY `library_books_backup.zip`, `library_code_and_docs_backup.zip` (with `git_repository.bundle`), and `backup_manifest.json` inside `__Backups__/` (`--full`, `--update --reason "..."`, `--verify`, `--prune-originals` `[--dry-run]`).
- [`git_commit_and_log.py`](./git_commit_and_log.py): End-of-workflow Git helper (`git status --short` -> `git add -A` -> `git commit -m "..."` -> `git log -n 5 --oneline`, exiting cleanly with `NO_CHANGES` if clean; `--dry-run`, `--backup` to chain `manage_backups.py --update` + `--verify`).
- `completeness_auditor/`: Mandatory read-only completeness checker (`python -m src.main "<target>" --audit` or `--batch --audit`); resolve any broken images, broken anchors, truncated endings, or missing chapters so books verify `LIKELY COMPLETE`.

## Notes

- External binaries such as W3C EPUBCheck (epubcheck.jar) and Real-ESRGAN are not bundled in this public repository.
- Run the unit and contract test suites with pytest tests/..