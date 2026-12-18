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
is longer (MT longer in 467 items, shorter in 440, same length in 293), so
length gives no advantage.

Chance is 50%.

### Languages and size

| Language | Code | Test items | Few-shot examples |
|---|---|---:|---:|
| Estonian | ET | 150 | 5 |
| Irish | GA | 150 | 5 |
| Hungarian | HU | 150 | 5 |
| Lithuanian | LT | 150 | 5 |
| Latvian | LV | 150 | 5 |
| Maltese | MT | 150 | 5 |
| Dutch | NL | 150 | 5 |
| Polish | PL | 150 | 5 |
| **Total** | | **1,200** | **40** |

In the test set, the gold is option A in 603 items and option B in 597.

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
  "candidate_texts": ["Bevriezing.", "Bevriezen."],
  "prompt": "Choose the Dutch option that, when inserted into the blank, makes the passage read most naturally and fluently. Reply with the option ID only.\n\nPassage:\nde volledige of gedeeltelijke confiscatie van hulpmiddelen, opbrengsten of goederen:\nHulpmiddelen.\n[BLANK]\n\nA. Bevriezing.\nB. Bevriezen.\nAnswer:",
  "choices": [" A", " B"],
  "gold": 0,
  "gold_candidate": "A"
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

## Evaluation

The metric is accuracy: the share of test items where the predicted option ID
matches the gold, reported per language and as the unweighted mean over the
8 languages.

## Baselines

Scores are debiased A/B accuracy from
[lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)
log-likelihoods. Each item is scored in both option orders (gold as A and gold
as B), and the model's preference for the gold over the MT is averaged over the
two orders. This removes the position bias many models show (for example always
answering "A"), so a model without any preference scores 0.5. Base models were
run 5-shot with the few-shot examples above; instruct models were run 0-shot
with their chat template.

| Model | Type | Setting | ET | GA | HU | LT | LV | MT | NL | PL | Avg |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Qwen/Qwen3.5-35B-A3B-Base` | base | 5-shot | 0.633 | 0.713 | 0.693 | 0.700 | 0.760 | 0.567 | 0.507 | 0.747 | **0.665** |
| `Qwen/Qwen3.5-9B-Base` | base | 5-shot | 0.693 | 0.580 | 0.713 | 0.600 | 0.753 | 0.620 | 0.573 | 0.673 | **0.651** |
| `utter-project/EuroLLM1.5-9B-Base` | base | 5-shot | 0.573 | 0.573 | 0.573 | 0.600 | 0.707 | 0.547 | 0.507 | 0.660 | **0.593** |
| `swiss-ai/Apertus-v1.5-8B-base` | base | 5-shot | 0.647 | 0.593 | 0.633 | 0.580 | 0.633 | 0.500 | 0.467 | 0.587 | **0.580** |
| `allenai/Olmo-3-1025-7B` | base | 5-shot | 0.573 | 0.533 | 0.607 | 0.640 | 0.580 | 0.367 | 0.573 | 0.527 | **0.550** |
| `Qwen/Qwen3.5-35B-A3B` | instruct | 0-shot, chat template | 0.613 | 0.540 | 0.547 | 0.580 | 0.700 | 0.513 | 0.527 | 0.613 | **0.579** |
| `allenai/Olmo-3-7B-Instruct` | instruct | 0-shot, chat template | 0.560 | 0.493 | 0.607 | 0.507 | 0.660 | 0.460 | 0.580 | 0.613 | **0.560** |
| `utter-project/EuroLLM1.5-9B-SFT` | instruct | 0-shot, chat template | 0.507 | 0.553 | 0.547 | 0.480 | 0.627 | 0.500 | 0.540 | 0.580 | **0.542** |
| `swiss-ai/Apertus-v1.5-8B` | instruct | 0-shot, chat template | 0.553 | 0.407 | 0.600 | 0.633 | 0.613 | 0.447 | 0.407 | 0.513 | **0.522** |
| `Qwen/Qwen3.5-9B` | instruct | 0-shot, chat template | 0.540 | 0.440 | 0.567 | 0.527 | 0.540 | 0.440 | 0.487 | 0.527 | **0.508** |

Apertus 1.5 models were evaluated with their text weights only (the vision and
audio components were removed). With 150 items per language, a single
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
