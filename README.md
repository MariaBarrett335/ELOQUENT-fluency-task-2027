# LFBx Gold vs MT: telling a post-edited sentence from its machine translation

A two-way fluency task in 8 European languages. Each item shows a short passage
of preceding context and two candidate continuations: the professionally
post-edited translation (the gold) and the raw machine translation it was edited
from. The task is to pick the option that makes the passage read most naturally
and fluently.

The task is a subset of the **Lingsoft‑EU Summaries PEMT dataset**, and a
variant of the additional test set of
[LFBx](https://huggingface.co/datasets/openeurollm/multilingual-lingsoft-fluency-benchmark).

## Task

Given a passage that ends in a blank and two options (A and B), choose the
option that, when inserted into the blank, makes the passage read most naturally
and fluently. One option is the post-edited sentence, the other is the raw MT.
Answer with the option ID (`A` or `B`).

Both options are always translations of the same source sentence, so the task
is about fluency rather than meaning. Every item contains exactly two options,
and no synthetic distractors are used: the gold cannot be identified by
comparing options with each other, only by judging which reads better. Options
are not length-matched, but the gold is shorter than the MT about as often as it
is longer (MT longer in 435 items, shorter in 413, same length in 287), so
length gives no advantage.

Chance is 50%.

### Languages and size

| Language | Code | Test items | Few-shot examples |
|---|---|---:|---:|
| Estonian | ET | 145 | 5 |
| Irish | GA | 147 | 5 |
| Hungarian | HU | 134 | 5 |
| Lithuanian | LT | 142 | 5 |
| Latvian | LV | 143 | 5 |
| Maltese | MT | 139 | 5 |
| Dutch | NL | 143 | 5 |
| Polish | PL | 142 | 5 |
| **Total** | | **1,135** | **40** |

In the test set, the gold is option A in 571 items and option B in 564.

Whitespace in all texts has been normalised: non-breaking and zero-width
characters were replaced or removed, so spacing cannot reveal which option is
the post-edit. Items whose two options differed only in spacing were dropped.

## Data format

Files are JSON Lines, one item per line, with these fields:

| Field | Description |
|---|---|
| `id` | Item ID, e.g. `NL-0001` (few-shot: `NL-shot1`) |
| `lang_code` | Language code |
| `preceding_context` | Up to two preceding sentences from the same document (may be empty) |
| `candidate_ids` | `["A", "B"]` |
| `candidate_texts` | The two options, in the order of `candidate_ids` |
| `prompt` | A ready-made prompt with instruction, passage, options and `Answer:` |
| `choices` | `[" A", " B"]`, the answer strings for log-likelihood scoring |
| `gold` | Index of the correct option (few-shot only) |
| `gold_candidate` | ID of the correct option, `A` or `B` (few-shot only) |

Example few-shot item (Dutch):

```json
{
  "id": "NL-shot1",
  "lang_code": "NL",
  "preceding_context": "de volledige of gedeeltelijke confiscatie van hulpmiddelen, opbrengsten of goederen:\nHulpmiddelen.",
  "candidate_ids": ["A", "B"],
  "candidate_texts": ["Bevriezen.", "Bevriezing."],
  "prompt": "Choose the Dutch option that, when inserted into the blank, makes the passage read most naturally and fluently. Reply with the option ID only.\n\nPassage:\nde volledige of gedeeltelijke confiscatie van hulpmiddelen, opbrengsten of goederen:\nHulpmiddelen.\n[BLANK]\n\nA. Bevriezen.\nB. Bevriezing.\nAnswer:",
  "choices": [" A", " B"],
  "gold": 1,
  "gold_candidate": "B"
}
```

Test items have the same fields without `gold` and `gold_candidate`.

### Files in this repository

```
fewshot/fewshot.jsonl                  all 40 labelled few-shot examples
fewshot/languages/<LANG>/fewshot.jsonl the 5 examples per language
baselines/baselines.csv                baseline scores per model and language
baselines/baselines.md                 the same table in Markdown
```

The few-shot examples are for in-context learning or prompt development. They
are not part of the test set.

## Scoring

**Submission.** Submit one prediction per test item: a CSV file with a header
and two columns, `id` (the item ID from the test file, e.g. `ET-0001`) and
`prediction` (`A` or `B`):

```csv
id,prediction
ET-0001,B
ET-0002,A
```

**Metric.** Accuracy, the share of test items where the prediction matches the
gold option, computed per language. The primary score is the macro-average
over the 8 languages (the unweighted mean of the per-language accuracies), and
systems are ranked by it. Missing IDs and predictions other than `A` or `B`
count as wrong. Chance is 0.5. Submissions are scored on the single option
order given in the test file; the gold is balanced between the positions (A in
571 items, B in 564).

The gold labels for the test set are held out, and submissions are scored by
the organisers.

**Main leaderboard.** Systems are ranked by macro-averaged accuracy in two
size tracks:

- **Small:** all models used at inference have at most 10B parameters.
- **Open:** any size.

Participants report the parameter count of all models used at inference.

**Largest improvement over an official baseline.** A second ranking rewards
improving a given model rather than scaling up. Participants pick one system
from the [Baselines](#baselines) table (model and setting) as their starting
point and must not increase model size: the system must have the same
parameter count. Fine-tuning, prompting, ensembling of the same model and data
augmentation are allowed. Improvement is the relative error reduction on the
macro-average over all 8 languages:

```
(acc_system - acc_baseline) / (1 - acc_baseline)
```

where `acc_baseline` is the value in the table for that model and setting.
Per-language gains are reported but not ranked. The organisers run a paired
bootstrap over test items against the baseline and report whether the gain is
significant. With about 140 items per language, differences under about 0.08
on a single language are within noise, which is why only the macro-average is
ranked.

**Baselines.** The baselines below were scored with
[lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)
log-likelihoods of the answer strings `" A"` and `" B"`. Each item was
presented in both option orders (gold as A and gold as B), and the model's
accuracy was averaged over the two orders (debiased accuracy). This keeps
position bias (for example always answering "A") from inflating the score, so a
model without any preference scores 0.5. Base models were run 5-shot with the
few-shot examples above; instruct models were run 0-shot with their chat
template. Debiased accuracy is how the baselines were computed; submissions are
scored on the single order given in the test file.

## Baselines

Debiased accuracy per language and macro-average (Avg); the best score in each
column is in bold.

| Model | Type | Setting | ET | GA | HU | LT | LV | MT | NL | PL | Avg |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Qwen/Qwen3.5-35B-A3B-Base` | base | 5-shot | 0.641 | **0.660** | **0.672** | 0.620 | 0.692 | 0.590 | 0.455 | **0.669** | **0.625** |
| `Qwen/Qwen3.5-9B-Base` | base | 5-shot | **0.710** | 0.544 | 0.664 | 0.472 | **0.713** | **0.597** | 0.503 | 0.634 | 0.605 |
| `utter-project/EuroLLM1.5-9B-Base` | base | 5-shot | 0.538 | 0.497 | 0.664 | **0.634** | 0.685 | 0.561 | 0.552 | 0.620 | 0.594 |
| `swiss-ai/Apertus-v1.5-8B-base` | base | 5-shot | 0.669 | 0.605 | 0.634 | 0.563 | 0.601 | 0.468 | 0.476 | 0.613 | 0.579 |
| `allenai/Olmo-3-1025-7B` | base | 5-shot | 0.586 | 0.524 | 0.612 | 0.592 | 0.545 | 0.424 | 0.538 | 0.493 | 0.539 |
| `allenai/Olmo-3-7B-Instruct` | instruct | 0-shot, chat template | 0.510 | 0.476 | 0.590 | 0.542 | 0.636 | 0.511 | **0.559** | 0.599 | 0.553 |
| `Qwen/Qwen3.5-35B-A3B` | instruct | 0-shot, chat template | 0.586 | 0.551 | 0.507 | 0.507 | 0.664 | 0.554 | 0.497 | 0.556 | 0.553 |
| `swiss-ai/Apertus-v1.5-8B` | instruct | 0-shot, chat template | 0.559 | 0.401 | 0.575 | 0.613 | 0.664 | 0.525 | 0.413 | 0.542 | 0.536 |
| `utter-project/EuroLLM1.5-9B-SFT` | instruct | 0-shot, chat template | 0.517 | 0.551 | 0.507 | 0.500 | 0.573 | 0.504 | 0.538 | 0.585 | 0.534 |
| `Qwen/Qwen3.5-9B` | instruct | 0-shot, chat template | 0.441 | 0.456 | 0.545 | 0.479 | 0.594 | 0.417 | 0.483 | 0.493 | 0.488 |

Apertus 1.5 models were evaluated with their text weights only (the vision and
audio components were removed). With 134 to 147 items per language, a single
language's score has an uncertainty of about ±0.08.

## Data source

The task is a subset of the Lingsoft‑EU Summaries PEMT dataset.

This work is supported by high-quality segmented data derived from the
professional translation and post-editing projects by Lingsoft under Summaries
of EU Legislation (2016-2025). Original editorial content © European Union,
re-used via the Publications Office of the European Union under the terms of the
Creative Commons Attribution 4.0 International (CC-BY 4.0) license. Proprietary
three-stage alignment and raw MT layers © Lingsoft.

## License

The code and documentation in this repository are released under the
[MIT License](LICENSE). The data remain subject to the terms in
[Data source](#data-source): the original editorial content is CC-BY 4.0 and
requires attribution to the European Union, and the raw MT layer is © Lingsoft.

## Citation

```bibtex
@inproceedings{nojonen2026lfbx,
  title     = {{LFBx}: A Fluency Benchmark from Post-Edits and Synthetic Distractors for 23 {European} Languages},
  author    = {Nojonen, Tapio and
               Barrett, Maria and
               Burdge, Jonathan and
               Gamba, Federica and
               Ginter, Filip and
               Hlavat{\'y}, Marko and
               Kanerva, Jenna and
               Kloudov{\'a}, V{\v{e}}ra and
               Laippala, Veronika and
               Lokrantz, Anna and
               Pol{\'a}kov{\'a}, Lucie and
               Pyysalo, Sampo and
               Stampoulidis, Georgios and
               Zautner, Daniel},
  booktitle = {Proceedings of [venue TBD]},
  year      = {2026},
  url       = {https://huggingface.co/datasets/openeurollm/multilingual-lingsoft-fluency-benchmark},
  note      = {Manuscript in preparation, not yet submitted}
}
```
