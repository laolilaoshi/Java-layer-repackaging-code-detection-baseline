# smali Repackaging Detection Dataset · realistic (14,080 entries)

A method-level smali snippet dataset for **repackaging / integrity check / virtual-environment detection** code,
supporting binary classification (or multi-label) tasks. Compared with the previous version
`smali_dataset/` (880/880 balanced), this version is re-proportioned and reorganized under the
assumption of "closer to real-world corpora".

---

## 1. Differences from the Previous Version

| Dimension | `smali_dataset` (old) | `smali_dataset_realistic` (this version) |
| --------- | --------------------- | ----------------------------------------- |
| Total | 1,760 | 14,080 |
| Positive:Negative ratio | 880 : 880 (1:1) | 880 : 13,200 (**1:15**, positives = 6.25%) |
| Negative composition | 100% "positive-mimicking" constructed benign snippets | **93.3% ordinary business code** + 6.7% natural use of sensitive APIs |
| App distribution | 352 apps, exactly 5 each | 760 apps, **7–112 each** (Zipf + cap) |
| `.line` debug info | None | 96.1% of snippets have it (equal for pos/neg) |
| Obfuscated class names | None | 25.0% of snippets have it (equal for pos/neg) |
| Method names | Negatives also carry positive-mimicking names like `isVirtual` | Negatives use benign semantic names (`computeDigest`, etc.) |
| Skeleton-family annotation | None | `skeleton_id`, 316 families, 47 held out |
| Syntax validation | Heuristic | **All 14,080 pass smali 3.0.5 assembly into dex** |

---

## 2. Directory Structure

```
smali_dataset_realistic/
├── smali/S00001.smali … S14080.smali   each file = one method-level snippet (filename is the id)
├── labels.csv                          main manifest (UTF-8 BOM, opens directly in Excel)
├── samples.jsonl                       machine-readable; labels/subcategories are arrays
├── splits.json                         two split schemes: by_app / by_skeleton
├── viewer.html                         offline viewer (single file, double-click to use)
├── README.md
├── QC.md                               QC report (statistics, validation, stage-1 simulation)
└── _build/                             generation & validation scripts (self-contained, reproducible)
    ├── generate_real.py                main generator
    ├── plain_templates.py              55 ordinary business-code templates
    ├── validate_snippets.py            smali assembler wrapper (hard syntax check)
    ├── build_viewer.py                 viewer builder
    ├── stats.json                      statistics snapshot
    └── tools/                          smali 3.0.5 + dependency jars
```

---

## 3. Field Description (labels.csv / samples.jsonl)

| Field | Description |
| ----- | ----------- |
| `id` / `file` | Sample id and corresponding smali file |
| `group` / `is_positive` / `label` | `POSITIVE`/`BENIGN`, and 1/0 binary label |
| `labels` | Multi-label array (jsonl) / `\|`-separated (csv); positives contain `REPACK`/`INTEGRITY`/`VIRTUAL`, negatives are `BENIGN` |
| `primary_label` / `subcategories` | Primary label and subcategories; negative subcategory = template family |
| `family` / `family_kind` | Template family name; source type: `guard_seed` (positive seed) / `plain_business` (ordinary business) / `api_natural_use` (natural use of sensitive API) |
| `strength` | Present only for some positives (strong/medium/weak), inherited from seed; empty if absent |
| `app_pkg` | Virtual app package name (760, Zipf distribution) |
| `source` | `seed_v2_pos` / `generated_plain` / `seed_v2_benign` |
| `synthetic` / `confidence` | All true; `silver` (seed reuse) / `bronze` (template-generated) |
| `obfuscated` | Whether the snippet had class-name obfuscation applied |
| `length_lines` | Snippet line count (positive median 22, negative 23; length is not a shortcut) |
| `skeleton_id` | Skeleton hash after abstracting registers/constants/strings/class names/method names (316 families) |
| `split_app` / `split_skeleton` | Assignment under the two split schemes, see Section 5 |
| `sha256_16` / `note` | Snippet hash and note |

---

## 4. Class Ratio: Why 1:15 Instead of 1:1

In real corpora, "repackaging-detection" methods typically account for **0.1%–1%** of all methods
(even in protected apps, only a dozen to a few dozen methods). A 1:1 ratio would severely
overestimate the positive prior, distorting threshold, precision, and recall; but sampling
directly at 1:1000 would make training infeasible.

This version adopts **1:15 (positives 6.25%)**, which is a "justified positive upsampling". If you
wish to treat it as an estimate of the real deployment distribution, apply prior calibration:

```
logit_real = logit_train + log(π_real / π_train) + log((1-π_train) / (1-π_real))
π_train = 0.0625,  π_real ≈ 0.003  (estimate from your own corpus)
logit_real ≈ logit_train + log(0.048) + log(1.0667) ≈ logit_train - 2.97
```

In other words: a decision threshold of 0.5 on this dataset corresponds to an effective threshold
of about 0.05 under the real distribution. When reporting precision, you **must** state the prior,
otherwise the number is meaningless.

---

## 5. Split Usage

- `split_app`: hash by `app_pkg` → train 11,008 / val 1,401 / test 1,671.
  Used to estimate "can it still be judged correctly on a different app", preventing same-app leakage.
- `split_skeleton`: hold out 15% by `skeleton_id` (47 families) → train 11,137 / test 2,943.
  Used to estimate "can it still be judged correctly with a different writing style", preventing template memorization.
- The two are **independent** and can be crossed: `split_app=train & split_skeleton=train` is the
  clean training set; results on `split_skeleton=test` are closest to true generalization.

---

## 6. Reproduction

```bash
cd _build
python3 generate_real.py      # regenerate smali/ + labels.csv + samples.jsonl + splits.json
python3 build_viewer.py       # rebuild viewer.html
python3 validate_snippets.py ../smali --batch 1200   # full syntax validation (requires java)
```

The generator depends only on `../smali_dataset/samples.jsonl` (the original backup of positive
seeds and benign seeds) and `plain_templates.py`, with the random seed fixed at `20261214`,
fully reproducible.
