# Julio Jurenito — RU → EN Translation & Pointed Evals

A fresh Russian-to-English translation experiment for Ilya Ehrenburg's 1921/1922 satire *The Extraordinary Adventures of Julio Jurenito and His Disciples* (*Необычайные похождения Хулио Хуренито и его учеников*), built with [EOAT v2](https://github.com/jenh/epub-ocr-and-translate).

> **Draft Status:** The complete 34-chapter edition in [`eoat-2026/gemma4-31b/`](eoat-2026/gemma4-31b/) (`google/gemma-4-31b-it`, **$0.0643**) is an **unproofread AI draft** — clean formatting (`0` empty segments, `0` XML/HTML/Cyrillic leaks across 734 segments), not yet human-edited. A higher-tier literary pass (`anthropic/claude-sonnet-5.6`, est. `~$3.01`) is planned next.

## Quick Links

- **Read the unproofread draft (`gemma4-31b`):**
  - English: [book_en.epub](eoat-2026/gemma4-31b/book_en.epub) · [book_en.pdf](eoat-2026/gemma4-31b/book_en.pdf)
  - Bilingual RU/EN: [book_bilingual.epub](eoat-2026/gemma4-31b/book_bilingual.epub) · [book_bilingual.pdf](eoat-2026/gemma4-31b/book_bilingual.pdf)
  - Editable Markdown chapters: [eoat-2026/gemma4-31b/md/](eoat-2026/gemma4-31b/md/)
- **12-model bake-off & reasoning-bloat findings:** [eoat-2026/BENCHMARK.md](eoat-2026/BENCHMARK.md)
- **Reusable 10-item pointed Chapter 1 eval rubric:** [eoat-2026/evals/ch01_traps.json](eoat-2026/evals/ch01_traps.json)
- **Canonical glossary & cleaned Russian source:** [glossary.json](eoat-2026/glossary.json) · [julio-jurenito-ru.md](eoat-2026/source/julio-jurenito-ru.md)
- **Credits & sources:** [eoat-2026/credits.md](eoat-2026/credits.md)

## Why Pointed Evals Matter

Generic automated checks (`empty`, XML leaks, Cyrillic leaks, output length) gave 8 very different models the **exact same 100% pass** on Chapter 1 — and even a fluency judge can miss meaning-flipping literalisms. A tiny 10-trap Chapter 1 rubric (*marc*, bowler hat, myrtle, Karamazov/Great Dane pun, *Comœdia*, gnawing-stomach idiom, *khronika* register, OCR typo resilience, *meerschaum* pipe, and *Clos de Vougeot* + ironic punchline) separated 12 models in minutes for pennies (`$0.21` total across all 14 runs, including the full 71,000-word draft). See [`eoat-2026/BENCHMARK.md`](eoat-2026/BENCHMARK.md).

## Repository Layout

- [`eoat-2026/`](eoat-2026/) — 2026 EOAT v2 full draft (EPUB/PDF/Markdown), benchmark, pointed eval rubric, glossary, and cleaned Russian source.
- [`legacy/`](legacy/) — Earlier archived experiments (old Amazon Translate RU/EN runs — including `"It's simple! gip-hip yura!"` at the novel's close — plus an unrelated 1921 *Century Magazine* story, `lewis.txt`).

## Copyright Note

*Julio Jurenito* (1921/1922) and `lewis.txt` (1921) were published prior to 1931 and are in the **US public domain**. Ilya Ehrenburg died in 1967, so copyright status differs in life+70 jurisdictions (e.g., EU/UK/Russia) until 2038.
