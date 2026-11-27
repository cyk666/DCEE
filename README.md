# CysecEE: A Chinese Document-Level Cybersecurity Event Extraction Dataset

CysecEE is a document-level event extraction dataset built on Chinese cyber threat intelligence (CTI)
reports. Each document reports exactly one cyber-attack event, and the task is to extract the event
arguments: **Attacker, Victim, Purpose, Time, Malware, Tool, Influence, Discoverer**.
There is **no trigger annotation**, and one role may have multiple arguments in a single document.

The dataset accompanies the paper *LLM-Driven Data Generation Supporting Document-Level Cybersecurity
Event Extraction*.

**Naming note.** The dataset was originally named **DCEE** (Document-level Cybersecurity Event Extraction).
In the paper it is called **CysecEE**; both names refer to the same data, and this repository uses CysecEE.

## Dataset at a glance

| Split | Documents | Annotation |
|---|---|---|
| train | 2,864 | LLM-generated from 50 seed reports |
| dev | 318 | LLM-generated, 10% synthetic split |
| test | 250 | Manually annotated |

An additional self-instruct baseline dataset (generated with Qwen2.5-72B-Instruct) is provided:

| Split | Documents |
|---|---|
| self_instruct train | 2,865 |
| self_instruct dev | 319 |

The processed files contain 2,864 / 318 / 250 documents, while the corresponding `origin/*.jsonl` files
contain 2,872 / 320 / 250. The difference comes from strict exact-substring span alignment during
processing: documents whose arguments cannot be located verbatim in the text (and documents whose event
ends up with no arguments at all) are discarded.

## Repository layout

```
.
├── README.md
├── annotation_guideline.md     # annotation principles and role definitions
├── event_template.json         # event type -> argument roles
├── roles_define.txt            # one-line definition per role
├── splits.json                 # 50 training seeds and 250 test document ids
├── data/                       # processed data in EventAug "woTgg" format
│   ├── cysecee_train_woTgg.json
│   ├── cysecee_dev_woTgg.json
│   ├── cysecee_test_woTgg.json
│   ├── cysecee_self_instruct_train_qwen2.5-72B.json
│   ├── cysecee_self_instruct_dev_qwen2.5-72B.json
│   └── cysecee_examples_woTgg.json          # 16 training documents (few-shot examples)
└── origin/                     # raw JSONL, before span alignment
    ├── train.jsonl
    ├── dev.jsonl
    ├── test.jsonl
    ├── self_instruct_train.jsonl
    └── self_instruct_dev.jsonl
```

## `origin/` vs `data/`

The two folders describe the same reports at different stages; `data/` is generated from `origin/`, so they
are not duplicates:

| | `origin/` | `data/` |
|---|---|---|
| Stage | raw annotations | processed EventAug "woTgg" format |
| Layout | one JSON object per line (`text` + `事件`) | a list of `[doc_id, record]` pairs |
| Fields | Chinese annotation fields, including `事件类型` / `攻击类型` and the legacy `攻击技术` / `攻击载体` | the eight English roles only; subtype and legacy fields are dropped |
| Span positions | not annotated (mention strings only) | `[sentence_idx, start_char, end_char]` for every mention found in the text |
| Filtering | all annotated documents | mentions not found verbatim are dropped; documents left with no argument are removed |
| Documents, CRG (train / dev / test) | 2,872 / 320 / 250 | 2,864 / 318 / 250 |
| Documents, self-instruct (train / dev) | 2,875 / 320 | 2,865 / 319 |
| Typical use | original annotation, attack subtypes, conversion to other formats | direct training and evaluation |

## Event schema

Single event type: `ATTACK`. The eight argument roles (Chinese names used in the raw annotations):

| Role | Chinese | Definition |
|---|---|---|
| Attacker | 攻击者 | The initiator or organizer of the attack event. |
| Victim | 攻击目标 | The victim of the attack event. |
| Purpose | 攻击目的 | The purpose or goal of the attack. |
| Time | 攻击时间 | The time of the attack event. |
| Malware | 恶意软件 | Names of malware used in the attack. |
| Tool | 利用工具 | Names of tools or techniques used in the attack. |
| Influence | 攻击后果 | The impact caused by the attack event. |
| Discoverer | 发现者 | The discoverer or reporter of the attack event. |

`候选实体` (Candidate) is also annotated in the raw files. It marks candidate entities relevant to the
document and is used for auxiliary entity recognition; it is **not** an event role and is excluded from
`recguid_eventname_eventdict_list` in the processed data (it is still kept in the span dictionaries).

See [annotation_guideline.md](annotation_guideline.md) for the full annotation rules.

## Data formats

### 1. Raw annotations (`origin/test.jsonl`)

One JSON object per report, one line per document:

```json
{
  "text": ["title", "sentence 1", "sentence 2", "..."],
  "事件": [
    {
      "事件类型": "网络攻击",
      "攻击类型": "勒索",
      "攻击者": ["..."],
      "攻击目标": ["..."],
      "攻击目的": ["..."],
      "攻击时间": ["..."],
      "恶意软件": ["..."],
      "利用工具": ["..."],
      "攻击后果": ["..."],
      "发现者": ["..."],
      "候选实体": ["..."]
    }
  ]
}
```

Note: many test documents were annotated with the earlier schema, which used `攻击技术` and `攻击载体`
instead of `恶意软件` and `利用工具`. The processing only maps the fields in the event schema above, so
those legacy fields are not mapped to `Malware` / `Tool`. As a result the processed
test set has fewer `Malware` and `Tool` arguments than train/dev. The raw files are kept unchanged.

### 2. Raw JSONL (`origin/*.jsonl`)

One document per line with the same `text` and `事件` fields as above. `origin/test.jsonl` contains the
250 test reports; `origin/train.jsonl` and `origin/dev.jsonl` contain the generated train/dev documents.
These files were converted into the processed format described below.

### 3. Processed data (`data/*.json`)

A list of `[doc_id, record]` pairs in the format used by EventAug / DUEE:

```json
[
  0,
  {
    "sentences": ["...", "..."],
    "ann_valid_mspans": ["APT32", "..."],
    "ann_valid_dranges": [[0, 3, 8], [1, 0, 5]],
    "ann_mspan2dranges": {"APT32": [[0, 3, 8]]},
    "ann_mspan2guess_field": {"APT32": ["Attacker"]},
    "recguid_eventname_eventdict_list": [
      [0, "ATTACK", {"Attacker": ["APT32"], "Victim": null, "Purpose": null,
                     "Time": null, "Malware": null, "Tool": null,
                     "Influence": null, "Discoverer": null}]
    ],
    "doc_type": "o2o"
  }
]
```

- `ann_valid_dranges`: `[sentence_index, start_char, end_char]`, end-exclusive.
- `ann_mspan2guess_field`: a mention may map to several roles.
- `recguid_eventname_eventdict_list`: one event per document (`o2o`); a role is either a list of
  mentions or `null`.
- All mentions are exact, case-sensitive substrings of `sentences[...]`.

## Splits

`splits.json` contains:

- `train_split`: ids of the 50 seed reports used for data generation;
- `test_split`: ids of the 250 manually annotated test reports.

The 50 seeds were selected from the 300 annotated reports as low-quality documents (6-8 roles missing),
so that the generation method has room to complete missing arguments. The remaining 250 reports form the
test set. The 250 test reports are provided in `origin/test.jsonl`.

Train/dev are a document-level 90/10 split of the generated data; a seed report can contribute documents
to both train and dev.

## Construction

1. **Source reports.** 300 Chinese CTI reports were collected from NSFOCUS
   (<https://nti.nsfocus.com/strategyReports>), 2022-2024. One security expert annotated them and a second
   expert verified the annotations.
2. **Seed selection.** 50 low-quality reports were randomly selected as seeds; the other 250 are the test
   set. The 250 test reports are released in `origin/test.jsonl`.
3. **CRG generation (train/dev).** Each seed is expanded with the Completion-Rewriting-Generation method
   using Qwen2-72B, producing up to 8 completion and 64 rewriting/augmentation documents per seed
   (3,192 documents). 10% of the generated documents are used as dev.
4. **Self-instruct baseline.** The same seeds are expanded with a one-step self-instruct pipeline using
   Qwen2.5-72B-Instruct-AWQ (3,195 documents), provided for comparison.
5. **Span alignment.** The raw annotations were converted into the processed format by locating every
   mention verbatim in the sentence list; mentions that cannot be found are dropped.

## Processing rules

Starting from the raw JSONL files, each document is converted into the processed format as follows:

- Every mention is located in the sentence list by exact, case-sensitive substring matching; mentions
  that cannot be found are dropped.
- A role with at least one valid mention becomes a list of mentions, otherwise `null`.
- `候选实体` mentions are added to `ann_valid_mspans` / `ann_mspan2guess_field` with the label `Candidate`,
  but are not part of the event arguments.
- Documents whose event has no valid argument at all are discarded.

`data/cysecee_examples_woTgg.json` contains the first 16 processed training documents, provided as few-shot
examples.

## Notes and limitations

- The released train/dev numbers (2,864 / 318) differ slightly from the paper table (2,855 / 320) because
  the data were regenerated after the paper's experiments were completed. The test set (250 documents) is
  unchanged.
- Train/dev are LLM-generated and inherit the generator's biases and errors; only the test set is fully
  manually annotated.
- Span matching is exact-substring and case-sensitive, so mentions whose case differs from the text
  (e.g. `ransomx` vs `RansomX`) are discarded during processing.
- As noted above, legacy `攻击技术` / `攻击载体` fields in the raw test annotations are not mapped to
  `Malware` / `Tool` during processing.

## Citation

If you use this dataset, please cite:

```bibtex
@inproceedings{chen2026llm,
  title={LLM-Driven Data Generation Supporting Document-Level Cybersecurity Event Extraction},
  author={Chen, Yikai and Lang, Bo and Xiao, Nan and Wei, Yi and Chen, Ruibo},
  booktitle={International Conference on Intelligent Computing},
  pages={381--392},
  year={2026},
  organization={Springer}
}
```

## Contact

For questions, please open an issue in this repository.
