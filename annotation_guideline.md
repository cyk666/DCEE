# Annotation Guideline

This document describes how the 300 source reports were annotated; the 250 test reports are released in
`origin/test.jsonl`.
The same schema is used by the LLM-generated training and development data.

## 1. Task definition

Given a Chinese cyber threat intelligence (CTI) report, identify the cyber-attack event it describes and
annotate the event arguments for eight roles:

**Attacker, Victim, Purpose, Time, Malware, Tool, Influence, Discoverer.**

- **No trigger annotation.** The event type is always `ATTACK`; there is no trigger word to label.
- **One event per document** (`doc_type: "o2o"`). A report may describe several related activities; the
  whole document is annotated as a single attack event.
- **Multiple arguments per role** are allowed, and the same mention may fill more than one role.
- **No normalization.** Arguments are text spans copied from the document, not canonicalized entities.

## 2. Basic principles

1. **Verbatim.** Every argument must be an exact substring of the report text. Do not rewrite, translate,
   shorten, expand, or correct spelling/case.
2. **Mentions, not concepts.** Annotate the textual mention as it appears (e.g. `美国金融公司`, not "financial
   companies in the US").
3. **Within one sentence.** An argument must be contained in a single sentence. A span cannot cross a
   sentence boundary.
4. **Null when absent.** If a role is not mentioned, leave it empty (`null`, or an empty list in the raw
   files). Do not write "not specified" or infer a value.
5. **Deduplicate.** The same mention string is recorded once per role, even if it occurs several times.
6. **Keep all occurrences.** If an identical mention string occurs in multiple sentences, all its positions
   are kept in the processed span fields (`ann_valid_dranges`).

## 3. Role definitions

| Role | Chinese | Definition | Examples |
|---|---|---|---|
| Attacker | 攻击者 | The initiator or organizer of the attack event. | `Lazarus Group`, `APT29`, `远程攻击者`, `内部人员` |
| Victim | 攻击目标 | The victim of the attack event, e.g. an organization, sector, region, or system. | `美国金融公司`, `某政府机构`, `Windows 系统` |
| Purpose | 攻击目的 | The purpose or goal of the attack. | `窃取资金`, `获取敏感数据` |
| Time | 攻击时间 | The time of the attack event, as expressed in the report. | `2023年6月`, `2022年3月15日` |
| Malware | 恶意软件 | Names of malware (families) used in the attack. | `Emotet`, `MyKings`, `WannaCry` |
| Tool | 利用工具 | Names of tools, techniques, exploits, or attack artifacts used in the attack. | `Cobalt Strike`, `恶意Excel文档`, `基于VBA的恶意宏` |
| Influence | 攻击后果 | The impact or damage caused by the attack. | `导致大量数据泄露`, `造成超过1000万美元损失` |
| Discoverer | 发现者 | The discoverer or reporter of the attack. | `奇安信`, `国家安全局`, `研究人员` |

Field names in the raw annotation files are the Chinese ones; the processed data uses the English role
names. The mapping is fixed by the event schema.

## 4. Candidate entities (候选实体)

`候选实体` marks entities that are relevant to the report but are **not** event arguments, for example
vulnerabilities, affected products, security vendors, or other domain terms whose role is not determined.
They are annotated separately to support auxiliary entity recognition.

In the processed data, candidate entities are included in `ann_valid_mspans` and
`ann_mspan2guess_field` (with the label `Candidate`) but are excluded from
`recguid_eventname_eventdict_list`.

## 5. Legacy fields

Reports annotated with the earlier schema use two additional fields:

- `攻击技术` - attack techniques (e.g. phishing, brute force);
- `攻击载体` - attack vectors / delivery artifacts (e.g. malicious documents).

These fields are **not** mapped to `Malware` or `Tool` during processing; they are kept only in the
raw files (`origin/test.jsonl`). Many test documents use this legacy schema, which is why the processed test set
contains relatively few `Malware` and `Tool` arguments. The raw annotations are provided unchanged so that
users can define their own mapping if needed.

## 6. Annotation workflow

1. One security expert annotated each of the 300 reports following this guideline.
2. A second expert verified every annotation.
3. Disagreements (missing arguments, incorrect spans, role confusion) were discussed and resolved before
   the files were finalized.

## 7. Worked example

Text (illustrative):

> 与朝鲜有关的 Lazarus Group APT组织 针对美国金融公司发起攻击，旨在窃取资金。
> 2023年6月，该组织部署了 Emotet 恶意软件，并利用恶意Excel文档和基于VBA的恶意宏进行投递。

Annotation:

```json
{
  "Attacker": ["Lazarus Group"],
  "Victim": ["美国金融公司"],
  "Purpose": ["窃取资金"],
  "Time": ["2023年6月"],
  "Malware": ["Emotet"],
  "Tool": ["恶意Excel文档和Microsoft Word文件", "基于VBA的恶意宏"],
  "Influence": null,
  "Discoverer": null
}
```

Note that every value appears verbatim in the text; roles that are not mentioned stay `null`.

## 8. Annotation file format

Each line of `origin/test.jsonl` is a JSON object with a `text` field (a list of sentences, title first)
and an `事件` field (a list with one event dictionary). See the README for details and for the processed
format.
