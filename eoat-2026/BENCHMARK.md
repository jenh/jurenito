# Benchmark & Pointed Evals — *Julio Jurenito* Chapter 1

## Why We Ran This

Before committing money (or a `$5` cap) to translating a 71,000-word 1921 satire, we ran a controlled bake-off on **Section 3 (*Глава первая*)**: **17 segments, 12,081 Russian chars (~1,800 words)**, all sharing the exact same cleaned glossary (`glossary.json`).

**Total spend across all 14 runs (12 models tested + full 34-chapter `gemma4-31b` draft): `$0.2100`.**

---

## The Pointed-Eval Insight

Every generic automated check — `empty = 0`, `XML leaks = 0`, `Cyrillic leaks = 0`, `short outputs = 0` — gave `openrouter/free`, `haiku-5.5`, `gemini-3.5-flash-lite`, `deepseek-v4.1-flash`, `gemma-4-31b-it`, `muse-ember-1.1`, `mistral-5-flash`, and `claude-sonnet-5.6` **the exact same 100% pass.**

Even a generic fluency judge would barely separate them, because lines like:
- *"this is not good for you"* (vs. *"none of your Good for you"*)
- *"wants to suck under the spoon"* (vs. *"a gnawing in the pit of her stomach"*)
- *"hemp pipe"* (vs. *"meerschaum pipe"*)
- *"drinking mare and calvados"* (vs. *"drinking marc and calvados"*)

are all **grammatically fluent English**.

What separated **12 models in minutes for pennies** was a **10-item pointed trap list** drawn directly from *Глава первая* (saved structurally in [`evals/ch01_traps.json`](evals/ch01_traps.json)):
1. **Domain/culture lexicon:** `мар` (marc brandy), `пенковую трубку` (meerschaum pipe), `«КлоВужо»` (*Clos de Vougeot*), `Комедиа` (*Comœdia*)
2. **Allusive pun:** `карамазовски-датского` (Dostoevsky *Brothers Karamazov* + Great Dane)
3. **Somatic idiom:** `сосет под ложечкой` (gnawing hunger in the pit of the stomach)
4. **Meaning-flipping irony:** `«это вам не добро»` (*"none of your Good for you"*, NOT *"this is not good for you"*)
5. **Journalistic register:** `хроника` (*"the stuff of the local news column"*)
6. **Natural phrasing vs. calque:** `отдала бабке` (*old woman in the country*, not *wet nurse* or literal *grandmother*)
7. **OCR-typo resilience:** `получите` (1999 Lib.ru OCR glitch for `получше`)
8. **Hidden reasoning-token bloat:** measuring actual `out_tokens` vs. expected (~3,500 tokens for Ch 1)

---

## Full 12-Model Leaderboard (Section 3 — *Глава первая*, 17 segments)

| Run | Model | Time | Tokens (In / Out) | Actual Cost | Est. Full Novel | Key Notes |
|---|---|---:|---:|---:|---:|---|
| **`sonnet56`** | `anthropic/claude-sonnet-5.6` | 39s | `7,259 / 6,072` | `$0.0752` | `~$3.01` | **Literary winner.** Nailed *marc*, Karamazov/Great Dane pun, *Clos de Vougeot*, *the stuff of the local news column*, *none of your Good for you*. (1 stray `<i>Comœdia</i>` tag.) |
| **`gem35lite`** | `google/gemini-3.5-flash-lite` | 16s | `4,980 / 3,512` | `$0.0103` | `~$0.41` | Very compact Cyrillic tokenizer (~30% fewer tokens). Got *Clos Vougeot*, *meerschaum*, *pit of her stomach*, *Caporal*. Slips: *mar*, *Jean-cot*, *wet nurse*, flat ending. |
| **`gemma4-31b`** | `google/gemma-4-31b-it` *(paid)* | 21s | `5,071 / 3,504` | `$0.0015` | `~$0.06` | **PoC winner / full draft built!** Nailed *Clos Vougeot*, *this is not your 'good'*, *chibouks*, *Jeannet*, silently fixed Lib.ru's `получите` OCR typo. Slips: *mar*, *clay pipe*. |
| **`ds-v41`** | `deepseek/deepseek-v4.1-flash-1214` | 20s | `5,545 / 3,581` | `$0.0017` | `~$0.07` | Great cheap open draft: *meerschaum*, *Caporal*, *Clos Vougeot*, *gnaws at her stomach*, *old woman in the country*. Slips: *mar*, flat *not goodness*. |
| **`muse-ember`** | `meta/muse-ember-1.1` | **11s** | `4,707 / 3,876` | `$0.0017` | `~$0.07` | **Fastest model tested!** Zero reasoning bloat; got *marc*, *meerschaum*, *Clos Vougeot*, *caporal*. Slips: *sucks under her breastbone*, *not good for you*. |
| `haiku55` | `anthropic/claude-haiku-5.5` | 25s | `7,254 / 5,201` | `$0.0033` | `~$0.13` | Clean, readable, cheap — tripped on *maraschino*, *CloVuzho*, *sucks beneath her ribs*. |
| `ds-v3` | `deepseek/deepseek-chat-v3-0324` | 1m12s | `5,535 / 3,432` | `$0.0075` | `~$0.30` | Solid prose, got *Comédia*, *meerschaum*, *not some 'good'*. Slips: *mare* (brandy → horse), *bromine*, *CloVougeot*. |
| `qwen37` | `qwen/qwen3.7-flash` | 56s | `5,100 / 3,448` | `$0.0006` | `~$0.024` | Caught *marc*, but gave *foam pipe*, leaked Cyrillic `о` in *CloVujо*, missed *черта* (devil vs. boundary). |
| `muse-glimmer` | `meta/muse-glimmer-1.5` | 43s | `5,394 / 13,495` | `$0.0163` | `~$0.65` | 3.5× reasoning bloat for worse results than Ember (*CloVuzho*, *briar pipe*, *boneless girl*). |
| `mistral5flash` | `mistralai/mistral-5-flash` | 1m20s | `5,131 / 18,442` | `$0.0061` | `~$0.24` | 5× reasoning bloat; got *marc* & *Clos Vougeot*, but gave **hemp pipe**, *Komedia*, *beyond the boundary*, *this is not good*. |
| `mistral5nano` | `mistralai/mistral-5-nano` | 1m1s | `5,131 / 18,824` | `$0.0031` | `~$0.12` | 5× reasoning bloat; *KloVuzho*, *clay pipe*, *not good for you*, gave the narrator the devil's tail. |
| `mistral4` | `mistralai/mistral-large-4-0` | *killed* | `909 / 9,171` *(b1)* | `$0.0199` | — | **10× reasoning bloat** (74s on 2 segments!). Killed after batch 1. |
| `or-free` | `openrouter/free` *(router)* | 1m17s* | — | `$0.0000` | `$0.00` | Router switched models mid-chapter: great intro, then *marzipan*, *velzhevulv*, *cauldron*, *broom*, *caramelski-danish*, *wants to suck under the spoon*, *KloVuj*. (*incl. intro) |
| `nemotron-free` | `nvidia/nemotron-3-ultra-550b-a55b:free` | 22s* | — | `$0.0000` | `$0.00` | Huge jump over `or-free` (*marc*, *Beelzebub*, *bowler hat*, *myrtle*, *Karamazov-Danish*, *bromide*), minor slips (*Clovujo*, *sucks under the spoon*). (*incl. intro) |

*(Note: `google/gemma-4-31b-it:free` and `z-ai/glm-5.3:free` both returned upstream HTTP `429` rate limits during testing.)*

---

## Key Takeaways

1. **Mandatory reasoning models are often a net negative for literary translation:** `mistral-large-4-0` (10× output tokens), `mistral-5-nano`/`flash` (5×), and `muse-glimmer-1.5` (3.5×) burned time and budget thinking — and still produced *"hemp pipe"*, *"KloVuzho"*, and flipped irony.
2. **A clean glossary pays huge dividends immediately:** The raw LLM glossary extraction produced `Hureniito`, `Kul`/`Kula` (splitting Mr. Cool's Russian genitive into a second character!), `Dale`, `Bambuci`, and `Erenburg`. Fixing those 6 canonical entries once kept every single downstream model consistent.
3. **Price ≠ literary quality at the low end:** `gemma-4-31b-it` (`~$0.06` full novel) beat `gemini-3.5-flash-lite` (`~$0.41`), `haiku-5.5` (`~$0.13`), `muse-glimmer-1.5` (`~$0.65`), and `mistral-5-flash` (`~$0.24`) on Ehrenburg's irony and OCR resilience — while `claude-sonnet-5.6` (`~$3.01`) stood clearly in its own literary tier above everything else.
4. **Pointed chapter-level evals beat blind benchmarks:** Pulling 10 concrete cultural/ironic traps from Chapter 1 exposed failures that zero automated formatting checks or generic fluency judges would ever flag.

---

## Session Timeline (Dec 29, 2026, EST)

**53 minutes, 28 seconds** wall-clock from first prompt to finished full-novel English and bilingual EPUB/PDFs (**~19 minutes** of actual compute; the remaining time was choosing models, editing the glossary, and reading results).

| Milestone | Time (EST) | Compute / Elapsed |
|---|---|---|
| First prompt | `22:52:14` | `0:00` |
| Found Lib.ru source, converted KOI8-R → MD, ingested 734 segments | `22:54–22:56` | ~1 min compute |
| Glossary extracted (`or-free`, 42 terms) + fixed 6 entries | `23:01–23:02` | **30s** compute |
| First readable Ch 1 EPUB/PDF (`or-free`) | `23:04:41` | **1m17s** compute *(~12.5m from start)* |
| Free-tier checks (`gemma-4:free` & `glm-5.3:free` 429, `nemotron-free`) | `23:06–23:08` | ~1 min compute |
| 3-way closed bake-off (`haiku55`, `gem35lite`, `sonnet56`, parallel) | `23:17–23:18` | **39s** compute |
| 5-way open bake-off (`ds-v41`, `gemma4-31b`, `qwen37`, `ds-v3`, `mistral4` killed) | `23:23–23:25` | **~2m30s** compute |
| Full novel on `gemma4-31b` (717 remaining segs) + QA + 4 EPUB/PDF builds | `23:32–23:45:42` | **12m55s** compute *(4-way Muse/Mistral-5 bake-off ran **in parallel** in 1m20s)* |

*(Afterward, `23:49–00:07` added ~18 minutes to push this repo, deliver the EPUB to a phone, run a security/copyright audit, archive `legacy/`, add the root README, and rename `master` → `main`.)*

---

## Exact Cumulative Spend (OpenRouter, Dec 29 2026)

| Run | Spend |
|---|---:|
| `sonnet56` (Ch 1) | `$0.0752` |
| `gemma4-31b` (Ch 1 + full 36-section novel) | `$0.0643` |
| `mistral4` (killed after batch 1) | `$0.0199` |
| `muse-glimmer` (Ch 1) | `$0.0163` |
| `gem35lite` (Ch 1) | `$0.0103` |
| `ds-v3` (Ch 1) | `$0.0075` |
| `mistral5flash` (Ch 1) | `$0.0061` |
| `haiku55` (Ch 1) | `$0.0033` |
| `mistral5nano` (Ch 1) | `$0.0031` |
| `ds-v41` (Ch 1) | `$0.0017` |
| `muse-ember` (Ch 1) | `$0.0017` |
| `qwen37` (Ch 1) | `$0.0006` |
| `or-free` (glossary + Ch 1) | `$0.0000` |
| `nemotron-free` (Ch 1) | `$0.0000` |
| **Grand Total** | **`$0.2100`** |
