# Julio Jurenito — EOAT v2 Translation (2026)

Complete Russian-to-English proof translation of Ilya Ehrenburg's *The Extraordinary Adventures of Julio Jurenito* (*Необычайные похождения Хулио Хуренито*, 1921/1922) — **734 segments across 36 sections** (title + subtitle, *Introduction*, and Chapters 1–34, ~71,000 source words).

Existing files at the root of this repository (`Julio-en-ru-amzn.txt`, `Julio-ru2.txt_ru_en_amazon.txt`, `lewis.txt`) were left untouched.

## Read the Full Draft (`google/gemma-4-31b-it` — `$0.0643`)

| Edition | Format | Size |
|---|---|---:|
| English | [book_en.epub](gemma4-31b/book_en.epub) | 590 KB |
| English | [book_en.pdf](gemma4-31b/book_en.pdf) | 1.2 MB |
| Bilingual RU/EN | [book_bilingual.epub](gemma4-31b/book_bilingual.epub) | 1.5 MB |
| Bilingual RU/EN | [book_bilingual.pdf](gemma4-31b/book_bilingual.pdf) | 2.2 MB |
| Editable chapters | [gemma4-31b/md/](gemma4-31b/md/) | 36 Markdown files |

**QA checks (all 734 segments):** `0` empty · `0` XML wrapper leaks · `0` HTML tags · `0` Cyrillic leaks · `0` truncated outputs.

## What's in This Folder

- [`BENCHMARK.md`](BENCHMARK.md) — Full story of tonight's **12-model Chapter 1 bake-off**, real costs, reasoning-token bloat traps, and why a 10-item **pointed eval** beat every generic metric.
- [`evals/ch01_traps.json`](evals/ch01_traps.json) — Reusable 10-trap Chapter 1 eval rubric (lexicon, allusions, idioms, meaning-flipping irony, register, and OCR resilience).
- [`glossary.json`](glossary.json) — Cleaned canonical character/place glossary (`Julio Jurenito`, `Mr. Cool`, `Monsieur Delhaie`, `Ercole Bambucci`, `Ilya Ehrenburg`, etc.).
- [`source/julio-jurenito-ru.md`](source/julio-jurenito-ru.md) — Cleaned UTF-8 Russian source text (converted from Lib.ru KOI8-R with surgical fixes for obvious 1999 OCR typos).
- [`credits.md`](credits.md) — Source, OCR, tooling, and model credits.

## Total Spend Tonight

- **`gemma4-31b` full novel (incl. Ch 1):** `$0.0643` (12m55s for the remaining 717 segments)
- **All 14 runs combined (12 models benchmarked + full novel draft):** **`$0.2100`**

## Planned Upgrade: `anthropic/claude-sonnet-5.6` (~$3.01 full novel)

In the Chapter 1 bake-off, `anthropic/claude-sonnet-5.6` was the clear literary winner (NYRB-Classics cadence, caught *marc*, the Karamazov/Great Dane pun, *Clos de Vougeot*, *"the stuff of the local news column"*, and *"This is the real thing, none of your Good for you"*). Local EOAT checkpoint already has Chapter 1 done in `~/books/julio-jurenito/.eoat/runs/sonnet56/`; resuming the remaining 717 segments is estimated at `~$2.95` (with `--max-cost 4.50`).
