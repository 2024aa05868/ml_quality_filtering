# StoryWeaver ML Quality Filter — Full Code Walkthrough

A friendly, line-by-line guide to every file in `ml_quality_filtering/`.

Start here if you already know **what** the project does (see the [README](../README.md)) and now want to know **which code does what**.

---

## How to read this document

| If you want… | Jump to |
|--------------|---------|
| The real-life idea and analogy | [1. The big picture](#1-the-big-picture) |
| How the parts talk to each other | [2. Architecture](#2-architecture) |
| What happens from start to finish | [3. Step-by-step flow](#3-step-by-step-flow) |
| A map of every file | [4. Which file does what](#4-which-file-does-what) |
| Line-by-line reading | [5. Line-by-line walkthroughs](#5-line-by-line-walkthroughs) |
| “If I change X, which file?” | [6. What to edit](#6-what-to-edit) |

The same logic lives in two places:

| Where | What it is |
|--------|------------|
| `ml_quality_filtering/src/*.py` | The real Python package (one file per job) |
| `storyweaver_quality_filtering_colab.ipynb` | The **same functions**, copied into one Google Colab notebook |

If you are reading the notebook: sections **4a–4e** are those `src/` files pasted in.

There is also one StoryWeaver (Rails) helper **outside** this folder:

- `lib/tasks/export_story_quality_data.rake` — pulls stories from the database into a CSV. That is **not** ML. It only prepares the spreadsheet.

---

## 1. The big picture

StoryWeaver has thousands of children’s stories in many languages. Some already have a human reviewer’s star rating (1–5). Most do not. Checking every story by hand would take forever.

**Analogy:** a huge school library.

- A few books already have a teacher’s stamp: “excellent” or “needs work.”
- Most books have no stamp.
- You cannot hire enough teachers to read every book.

So you train a **smart library assistant**:

1. It studies the books teachers already graded.
2. It learns patterns: clear writing, complete stories, and popular books tend to be “good”; messy, very short, or often-flagged books tend to be “weak.”
3. It walks the rest of the shelves and puts a **score from 0 to 100** on each book.
4. Librarians still make the final decision. The assistant only **sorts the pile**.

That assistant is this code. It does **not** replace reviewers. It pre-screens stories at scale.

**Label rule** (same idea StoryWeaver already uses):

- **4 or 5 stars** → high quality (`1`)
- **Below 4 stars** → low quality (`0`)
- **No stars** → unreviewed (may still be scored)

**Final score mix:**

| Voice | Weight | In plain words |
|-------|--------|----------------|
| Fast classroom models | 25% | A quick first impression |
| Deeper language model (usually XLM-RoBERTa) | 50% | The main, more careful reader |
| Reader engagement | 15% | Popular stories score a bit higher; flagged stories lose points |
| Human reviewer stars | 10% | If a person already rated it, that still counts a little |

```
quality_score = (
  0.25 × baseline_proba +
  0.50 × transformer_proba +
  0.15 × engagement_score +
  0.10 × reviewer_signal
) × 100
```

---

## 2. Architecture

The code is a **pipeline**: a line of workers. Each does one job, then hands the result to the next.

```
Stories (spreadsheet)
        │
        ▼
   Data Loader          “Open the box and sort the stories.”
        │
        ▼
   Text Cleaner         “Remove messy website formatting.”
        │
        ▼
   Feature Builder      “Turn words and stats into numbers the models can use.”
        │
        ├──► Fast classroom models (quick first opinion)
        │
        ├──► Deeper language models (careful second opinion)
        │
        └──► Helper for unreviewed stories (guess only when very sure)
                │
                ▼
         Score Mixer    “Blend all opinions into one 0–100 score.”
                │
                ▼
         Ranked list + reports
```

`src/pipeline.py` is the **only** file that runs the whole process. Everyone else is a specialist.

When you run:

```bash
python -m ml_quality_filtering.src.pipeline --data ml_quality_filtering/data/sample_stories.csv
```

`run_pipeline()` calls the other files **in this order**:

```
1. data_loader.py        load stories + make high/low labels
2. preprocessing.py      clean the text
3. data_loader.py        split reviewed vs unreviewed
4. baseline_models.py    train the 3 fast models
5. bert_model.py         train the 2 deep language models
6. evaluation.py         grade the models
7. semi_supervised.py    guess labels for unreviewed stories
8. quality_scorer.py     mix everything into a 0–100 score
9. report_pdf.py         write the PDF report
```

---

## 3. Step-by-step flow

1. **Gather stories.** Export from StoryWeaver into a CSV (or use the 10-story demo).
2. **Loader opens the file.** Drops stories shorter than ~10 words. Turns star ratings into high/low.
3. **Cleaner tidies the writing.** Strips HTML tags and extra spaces.
4. **Two piles.** Labeled = has stars (answer key). Unlabeled = no stars.
5. **Fast models study Pile A.** TF-IDF words + length + reads/flags → Logistic Regression, Naive Bayes, Random Forest.
6. **Deeper readers take a turn** (if a GPU is available): mBERT and XLM-RoBERTa. Can be skipped with `--skip-transformers`.
7. **Everyone is graded.** Accuracy, F1, confusion matrices vs real reviewers.
8. **Unreviewed stories get a careful guess.** Self-training; only keep a stamp if confidence ≥ ~85%.
9. **Every story gets a 0–100 score** and a rank.
10. **Results are saved.**

| Output file | What a non-technical person can do with it |
|-------------|--------------------------------------------|
| `output/quality_rankings.csv` | Open in Excel. Sort by score. See which stories to review first. |
| `output/data_summary.json` | Counts of labeled / unlabeled stories and languages. |
| `output/evaluation_report.json` | How well the models matched human reviewers. |
| `output/quality_report.pdf` | Printable summary with charts, top stories, and lowest-ranked stories. |

---

## 4. Which file does what

### 4.1 Settings and data (not “thinking” code)

| File | Everyday job |
|------|----------------|
| `config.yaml` | Knobs: “4 stars = high,” score weights, which models to train |
| `requirements.txt` | Python libraries to install |
| `data/sample_stories.csv` | Tiny 10-story demo (English, Hindi, Tamil, Spanish, French) |
| `lib/tasks/export_story_quality_data.rake` | Export real stories from the StoryWeaver database |

### 4.2 Python specialists

| File | Everyday job | Who it talks to |
|------|----------------|-----------------|
| `src/pipeline.py` | Conductor. Calls everyone in order. | All of the files below |
| `src/data_loader.py` | Open CSV, make high/low labels, split piles | Hands rows to the text cleaner |
| `src/preprocessing.py` | Strip HTML, tidy spaces | Hands clean text to the feature builder |
| `src/features.py` | Word scores + length + reads/flags as numbers | Used by the fast models and the unreviewed helper |
| `src/baseline_models.py` | Train 3 fast classifiers | Sends confidence to the score mixer |
| `src/bert_model.py` | Fine-tune mBERT + XLM-RoBERTa | Sends a stronger opinion to the score mixer |
| `src/semi_supervised.py` | Guess labels for unreviewed stories if very sure | Expands the training pile carefully |
| `src/quality_scorer.py` | Mix four voices into 0–100 and rank | Writes the ranked list |
| `src/evaluation.py` | Report card for **models**, not stories | Writes `evaluation_report.json` |
| `src/report_pdf.py` | Printable booklet of charts and tables | Reads the outputs above |

**Tiny walkthrough of one story** (“The Little Sparrow”, 5 stars, many reads):

1. `data_loader.py` — rating 5 → label **high (1)**
2. `preprocessing.py` — HTML gone, plain sentences left
3. `features.py` + `baseline_models.py` — “this looks like other good stories”
4. `bert_model.py` — deeper reader also says “high”
5. `quality_scorer.py` — mix with reads and stars → score around **60+**, high rank
6. That row lands in `output/quality_rankings.csv`

---

## 5. Line-by-line walkthroughs

Read these in order. Later files assume you know what earlier files returned.

---

### 5.1 `src/pipeline.py` — the conductor

This file does not “think.” It only **calls other files in order**.

#### Header

```python
#!/usr/bin/env python3
```

If someone runs this file, use Python 3.

The docstring shows the two common commands: full run, or `--skip-transformers` (skip the slow language models).

#### Imports

```python
import argparse   # flags like --data
import sys        # print errors
from pathlib import Path
import pandas as pd
```

Then it imports the specialists: `train_baseline_models`, `load_config`, `load_story_dataset`, `derive_quality_labels`, `split_labeled_unlabeled`, `export_split_summary`, `compare_models`, `save_evaluation_report`, `generate_quality_report`, `preprocess_dataframe`, `compute_quality_scores`, `self_training_baseline`.

**`bert_model` is not imported yet.** The slow models load later, only if you actually want them.

#### `run_pipeline(...)`

Arguments:

- `data_path` — where the CSV is
- `config_path` — where `config.yaml` is
- `output_dir` — where to save results
- `skip_transformers` — `True` = skip the slow models
- `skip_bert` — old name for the same flag

```python
if skip_bert is not None:
    skip_transformers = skip_bert
```

Old notebooks used `--skip-bert`. Treat the old name as the new name.

#### Step A — settings and output folder

```python
config = load_config(config_path)
output = Path(output_dir)
output.mkdir(parents=True, exist_ok=True)
```

Open `config.yaml`. Create `output/` if needed.

#### Step B — load stories

```python
df = load_story_dataset(data_path, config)
text_col = config["data"]["text_column"]          # usually "full_text"
label_col = config["data"].get("label_column", "quality_label")
```

`df` is a spreadsheet in memory. `.get(..., "quality_label")` means: if config forgot the name, use `quality_label`.

#### Step C — clean text

```python
df = preprocess_dataframe(df, text_col, config)
```

Every story’s HTML is stripped. `df` is now the cleaned spreadsheet.

#### Step D — two piles

```python
labeled, unlabeled = split_labeled_unlabeled(df)
```

- `labeled` = already has a star rating (answer key)
- `unlabeled` = no rating

The `if labeled.empty:` block is a safety net: try again from `quality_label`, or derive labels from leftover star ratings.

#### Step E — headcount

```python
data_summary = export_split_summary(labeled, unlabeled, output / "data_summary.json")
print(f"Labeled stories: {len(labeled)}, Unlabeled: {len(unlabeled)}")
```

Writes how many stories, which languages, and how many high vs low.

#### Step F — three fast models

```python
baseline_results = train_baseline_models(labeled, text_col, label_col, config)
```

Trains Logistic Regression, Naive Bayes, and Random Forest **only on labeled stories**.

The result bag looks like:

```
{
  "vectorizer": <the word-counter>,
  "logistic_regression": { classifier, scores, predictions, probabilities },
  "naive_bayes": { ... },
  "random_forest": { ... }
}
```

The loop skips `"vectorizer"` (a tool, not a model), stores each model as `baseline_logistic_regression`, and prints cross-validated F1.

**F1** ≈ “how well did this model agree with reviewers, balancing false alarms and missed weak stories.”

#### Step G — slow language models

```python
transformer_results = {}
if not skip_transformers:
    try:
        from .bert_model import train_all_transformers
        transformer_results = train_all_transformers(...)
    except Exception as exc:
        print(f"Transformer training skipped: {exc}", file=sys.stderr)
```

Import the heavy file **only now**. If PyTorch is missing or training fails, **don’t crash**. Continue with the fast models.

#### Step H — grade every model

```python
evaluation = compare_models(model_comparison)
save_evaluation_report(evaluation, str(output / "evaluation_report.json"))
```

This is a report card for the **models**, not a score for stories.

#### Step I — unreviewed stories

If the unlabeled pile is not empty, call `self_training_baseline`. Only stamp a guess when very confident. `ss_result` holds those guessed labels. If every story already has a rating, this is skipped.

#### Step J — prepare numbers for the mixer

```python
best_baseline = baseline_results.get("logistic_regression", {})
baseline_proba = best_baseline.get("y_proba")
scoring_df = labeled.copy()
```

`y_proba` is only for the **test slice** (20% of labeled stories), not every story.

```python
if baseline_proba is not None and len(baseline_proba) == len(scoring_df):
    pass
else:
    baseline_proba = None
```

If the lengths don’t match (they usually don’t), throw those probabilities away. The mixer will later use a neutral **0.5**.

If transformers were trained, pick the primary one (usually XLM-RoBERTa) and take its `y_proba` too.

```python
if ss_result and not unlabeled.empty:
    scoring_df = pd.concat([labeled, unlabeled], ignore_index=True)
    baseline_proba = None
    transformer_proba = None
```

If we also want to rank unreviewed stories: glue both piles together and **clear** the ML probabilities. Those lists were only for a small test set, not one number per story in this bigger table. The score will then lean on **reads, flags, and stars**.

That is why a small demo run may show `baseline_proba = 0.5` for every row: the pipeline chose safety over a mismatched list.

#### Step K — mix the 0–100 score

```python
ranked = compute_quality_scores(scoring_df, baseline_proba=..., transformer_proba=..., config=config)
ranked.to_csv(output / "quality_rankings.csv", index=False)
```

`ranked` is the spreadsheet plus `quality_score` and `quality_rank`, sorted best-first.

#### Step L — PDF

`generate_quality_report(...)` builds `quality_report.pdf`. The `{ k: v for k, v in ... }` line means: pass the models, but not the vectorizer tool.

#### Step M — return a results bag

Returns evaluation, baseline results, transformer results, semi-supervised output, and rankings so the notebook can draw charts.

#### The front door — `main()`

`argparse` reads `--data`, `--config`, `--output`, `--skip-transformers` (also `--skip-bert`). Then it calls `run_pipeline`.

```python
if __name__ == "__main__":
    main()
```

Only run `main()` if this file was launched directly. The notebook can call `run_pipeline(...)` without accidentally running `main()`.

---

### 5.2 `src/data_loader.py` — open the box and sort

**Job:** open the spreadsheet, turn stars into high/low, split reviewed vs unreviewed.

#### `load_config`

```python
with open(config_path) as handle:
    return yaml.safe_load(handle)
```

Turns `config.yaml` into a Python dictionary. After this, `config["labels"]["good_threshold"]` is `4`.

#### `load_story_dataset`

1. `pd.read_csv` — one row = one story.
2. If the configured text column is missing but `full_text` exists, use `full_text`.
3. Empty text cells become `""`.
4. **Drop stories with fewer than `min_word_count` words** (default 10).
5. If `quality_label` is missing, call `derive_quality_labels`.
6. If `max_samples` is set, keep only that many rows (speed limit).
7. Renumber rows and return.

#### `derive_quality_labels`

This is the rule: **4+ stars = high**.

```python
ratings = pd.to_numeric(df["reviewer_rating"], errors="coerce")
df[label_col] = (ratings >= threshold).astype(int)
```

| Stars | `>= 4`? | Stored as |
|-------|---------|-----------|
| 5 | True | **1** (high) |
| 4 | True | **1** (high) |
| 3 | False | **0** (low) |
| 1 | False | **0** (low) |
| missing | False | **0** |

Missing ratings become `0` here, but that is okay: `split_labeled_unlabeled` **removes** those rows from the training pile. They go to the unlabeled pile and are never used as “low quality” answers.

No `reviewer_rating` column at all? Raise a clear error.

#### `split_labeled_unlabeled`

```python
labeled = df[df["reviewer_rating"].notna()].copy()
unlabeled = df[df["reviewer_rating"].isna()].copy()
```

Splits on **star rating**, not on `quality_label`.

- `notna()` = has a value → Pile A
- `isna()` = empty → Pile B

`pipeline.py` trains models **only on Pile A**.

#### `export_split_summary`

Writes `data_summary.json`: labeled/unlabeled counts, languages in the labeled pile, high vs low class balance.

#### Mini example

- *The Little Sparrow*, 5 stars, 142 words → keep → label 1 → **labeled pile**
- *Le chat curieux*, no stars → keep → **unlabeled pile** (not used as a training answer)

---

### 5.3 `src/preprocessing.py` — tidy the writing

**Job:** turn messy website HTML into clean story words.

`pipeline.py` calls `preprocess_dataframe`. That function calls the others.

#### `strip_html`

Empty text → `""`. Otherwise BeautifulSoup peels tags and `unescape` turns `&amp;` into `&`.

```html
<p>The <b>sparrow</b> flew.</p>   →   "The sparrow flew."
```

#### `normalize_whitespace`

```python
return re.sub(r"\s+", " ", text).strip()
```

One or more spaces/tabs/newlines → a single space. Trim the ends.

#### `preprocess_story_text` (one story)

1. Read `config["preprocessing"]`.
2. Strip HTML unless `remove_html: false`.
3. Always tidy spaces.
4. Lowercase only if `lowercase: true` (default **false**, so Hindi/Tamil casing is preserved).
5. Drop tokens shorter than `min_token_length` (default 2).
6. Glue the rest back into one string.

`"A tiny sparrow."` → drop `"A"` → `"tiny sparrow."`  
Tradeoff: less noise, a few tiny words lost.

#### `preprocess_dataframe` (every story)

Copy the spreadsheet. Run `preprocess_story_text` on every row. Drop rows that became empty. Title, language, stars, and reads are untouched.

---

### 5.4 `src/features.py` — turn a story into numbers

The fast models cannot read sentences the way people do. This file builds a numeric report card. **Not used by** mBERT / XLM-RoBERTa (those read the raw text).

#### `build_tfidf_vectorizer`

```python
TfidfVectorizer(max_features=10000, ngram_range=(1, 2), min_df=2, sublinear_tf=True)
```

**TF-IDF in one sentence:** a word scores high if it appears a lot in *this* story but is rare across stories.

- at most 10,000 words/phrases
- single words **and** two-word phrases
- ignore anything that appears in only 1 story
- `sublinear_tf` compresses very frequent words a bit

#### `extract_engagement_features`

Returns two columns:

| Column | Meaning |
|--------|---------|
| `log(reads+1)` | popularity, compressed so viral stories don’t dominate |
| `1 − clip(flags, 0, 10)/10` | trust (0 flags → 1.0, 10+ flags → 0.0) |

#### `extract_metadata_features`

Returns four columns: `word_count`, `page_count`, `reading_level`, and `1` if `derivation_type == "translated"` else `0`.

Together with TF-IDF, each story becomes:

```
[ lots of word scores... | word_count | pages | level | translated? | log_reads | trust ]
```

---

### 5.5 `src/baseline_models.py` — three fast classroom models

**Job:** turn cleaned stories into numbers, then train three “high vs low” models. This is the first place actual machine learning happens.

#### `_get_model`

A menu of three untrained models:

| Name | Everyday picture | Extra settings |
|------|------------------|----------------|
| Logistic Regression | a straight “yes/no” line | `class_weight="balanced"` so the rarer class isn’t ignored; `max_iter=1000`; `random_state=42` |
| Naive Bayes | “these words usually appear in good stories” | none |
| Random Forest | 200 small decision trees voting | 200 trees; also balanced; seed 42 |

Unknown name in config → clear error.

#### `build_feature_matrix`

1. Get every story’s cleaned text.
2. **Training** (`vectorizer is None`): build a new word-counter (`fit_transform`).
3. **Test / later** (vectorizer already exists): only `transform` with the same dictionary. Otherwise the test set would cheat / mismatch.
4. Glue TF-IDF to metadata + engagement.
5. Convert extra columns to sparse format and `hstack` them.
6. Return `(combined_matrix, vectorizer)`.

#### `train_baseline_models`

Called with the **labeled pile only**.

1. `y` = answer key `[1, 1, 0, ...]`.
2. Split **80% train / 20% test**, `random_state=42`, `stratify=y` (same high/low mix in both piles).
3. Build `X_train` (learn the dictionary) and `X_test` (reuse it).
4. For each model name in config:
   - `.fit(X_train, y_train)` = study
   - Cross-validation F1 on the training set (up to 5 folds, but never more folds than the rarer class count, and at least 2)
   - `.predict(X_test)` → 0/1 guesses
   - `.predict_proba(X_test)[:, 1]` → P(high quality)
5. Pack `{ classifier, cv_f1_mean, cv_f1_std, y_test, y_pred, y_proba }` per model.

**This `y_proba` is the list `pipeline.py` later tries to feed the score mixer** — and usually cannot, because it is only 20% as long as the full labeled set.

#### `save_baseline_artifacts`

Saves the vectorizer and each trained model with `joblib`. **`pipeline.py` does not call this today.** It is a spare tool.

#### Mini example

“The Little Sparrow” → TF-IDF + 142 words, 6 pages, level 1, not a translation, many reads, 0 flags → one fat number row → three models learn: “rows like this are usually high quality.”

---

### 5.6 `src/bert_model.py` — two careful multilingual readers

**Job:** take a model that already understands many languages, and teach it StoryWeaver’s idea of high vs low quality.

| Config key | Real model name | Role |
|------------|-----------------|------|
| `bert` | `bert-base-multilingual-cased` | classic multilingual BERT |
| `xlm_roberta` | `xlm-roberta-base` | usually stronger across languages; default main voice (50% of the score) |

Fast models are classroom quizzes on word lists. These are two experienced multilingual readers who get a short extra course.

#### `DEFAULT_TRANSFORMERS`

A tiny phone book from nickname → download name.

#### `resolve_transformer_configs`

Builds the list of models to train.

Default study knobs:

- `max_length: 256` — read at most ~a few paragraphs
- `batch_size: 8` — 8 stories at a time
- `epochs: 3` — walk the training set 3 times
- `learning_rate: 2e-5` — small steps, so we don’t smash existing knowledge
- `warmup_ratio: 0.1` — start gently for the first 10% of steps

Then:

1. Overlay any knobs from `config["transformers"]`.
2. Walk `transformers.models`. Skip a model set to `null` / `false`.
3. Allow a per-model dictionary (`enabled`, its own `epochs`, etc.).
4. If the new `models` block is missing, fall back to the old single `bert:` section.

What comes out:

```
[
  { key: "bert",        model_name: "bert-base-multilingual-cased", epochs: 3, ... },
  { key: "xlm_roberta", model_name: "xlm-roberta-base",             epochs: 3, ... }
]
```

#### `primary_transformer_key`

If config says `primary: xlm_roberta`, use that. Else prefer XLM-RoBERTa if it was trained. Else first model. Else `"bert"`.

#### `train_transformer_classifier` (one reader)

Heavy libraries (`torch`, `transformers`) are imported **inside** the function. If you pass `--skip-transformers`, they never load.

**Inner class `StoryDataset`:** a waiter. When the trainer asks for story #17:

- tokenize it (`truncation=True`, pad to 256)
- attach the 0/1 label
- return tensors

**Download the pretrained reader:**

```python
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForSequenceClassification.from_pretrained(model_name, num_labels=2)
```

`num_labels=2` adds a brand-new head: “high” vs “low.” First run downloads several hundred MB.

**Split** 80/20 with the same seed as the fast models. **Difference:** these models get **raw cleaned text**, not the TF-IDF table.

**Device:** GPU if available, else CPU.

**Optimizer:** AdamW at `2e-5`, plus a warmup-then-decay learning-rate schedule.

**Training loop** (everyday version of one batch of 8):

1. Show 8 stories and the true stamps.
2. Model guesses.
3. Measure the mistake (`loss`).
4. Nudge the knobs (`backward` + `optimizer.step`).
5. Wipe leftover gradients.

After 3 epochs, every training story has been seen three times.

**Exam:**

```python
model.eval()
with torch.no_grad():
    ...
    probs = softmax(logits)[:, 1]   # P(high quality)
    preds = argmax(logits)          # 0 or 1
```

Returns the same shape of bag as the fast models, plus `model` and `tokenizer`.

#### `train_all_transformers`

**This is what `pipeline.py` calls.** Loop: train mBERT, then XLM-RoBERTa.

#### `train_bert_classifier`

Old shortcut that only trains mBERT. The Colab notebook still uses this name.

#### `predict_transformer_proba`

For a list of new stories, return P(high) one at a time. `semi_supervised.py` can call this. `pipeline.py` does **not** call it by default.

`predict_bert_proba` is an old alias for the same function.

---

### 5.7 `src/semi_supervised.py` — guess only when very sure

**Job:** most stories have no reviewer. Don’t waste them. Guess a label only when confidence ≥ ~85%.

Analogy: a student who may write an answer only if they are at least 85% sure.

`pipeline.py` only calls **`self_training_baseline`**. The transformer version is an extra tool.

#### `self_training_baseline`

1. Glue labeled + unlabeled into one table (reviewed first).
2. Build a label list: known 0/1 for reviewed rows, **`-1`** for unknown (sklearn’s convention).
3. Build the number table for everyone (`build_feature_matrix`).
4. Wrap a fresh Logistic Regression in `SelfTrainingClassifier(threshold=0.85, max_iter=3)`.
5. `.fit` internally:
   - train on rows that already have 0/1
   - predict the `-1` rows
   - if confidence ≥ 0.85, promote that guess to a real label
   - retrain including those new stamps
   - repeat up to 3 rounds
6. Predict final 0/1 and P(high) on the unreviewed pile only.
7. Count `newly_labeled` (how many got a 0 or 1).
8. Return the helper, the guesses, and `augmented_df` (reviewed rows plus unreviewed rows wearing a guessed label and `is_pseudo_labeled=True`).

**Honest note:** `pipeline.py` currently uses `ss_result` mainly for that count and the PDF page. When it scores everyone, it **clears** ML probabilities and ranks with engagement + reviewer stars. The guessed labels are not written into `quality_rankings.csv` today.

#### `pseudo_label_with_transformer` (spare tool)

One-shot stamp from the deep model: `pseudo_label = 1` if P(high) ≥ 0.85.  
`is_confident` is True if the model is sure **either way** (very high **or** very low).

`pipeline.py` does **not** call this. `pseudo_label_with_bert` is the old name.

---

### 5.8 `src/evaluation.py` — report card for the models

This file does **not** score stories. It scores **models**.

| Metric | Everyday question |
|--------|-------------------|
| Accuracy | What fraction did we get right? |
| Precision | When we said “high,” how often were we right? |
| Recall | Of the real high stories, how many did we catch? |
| F1 | A balance of precision and recall |
| Confusion matrix | The 2×2 grid of right/wrong |
| ROC-AUC | How well do the 0–1 confidences rank good above bad? |

#### `evaluate_predictions`

Computes all of the above. `zero_division=0` means: if a model never predicted “high,” don’t crash; call that metric 0.

Confusion matrix:

```
                 predicted low    predicted high
actually low         TN                FP
actually high        FN                TP
```

- **TN** correctly said “low”
- **FP** said “high” but it was low (false alarm)
- **FN** said “low” but it was high (missed a good story)
- **TP** correctly said “high”

ROC-AUC is added only when probabilities exist **and** both classes appear in the test set (skipped on a tiny demo that has only one class).

#### `compare_models`

Loops the big results box from `pipeline.py` (`baseline_logistic_regression`, `bert`, `xlm_roberta`, …) and returns one report card each.

#### `save_evaluation_report`

Writes `evaluation_report.json`.

---

### 5.9 `src/quality_scorer.py` — mix four voices into one grade

This file **creates the number** you see in the rankings. `pipeline.py` decides **who** gets scored and **whether** ML probabilities can be trusted. This file only does the **math**.

#### `compute_engagement_score` → 0–1

1. Treat missing reads/flags as 0.
2. If anyone has reads: `log1p(reads) / log1p(max_reads)` so the most-read story = 1.0 and unread = 0.0. The log compresses huge counts.
3. Flag penalty = `flags / (max_flags + 1)`, clipped to 0–1.
4. Return `read_score * (1 - 0.5 * flag_penalty)`, clipped to 0–1.

Flags pull the score down, but only by **up to half**. A popular flagged story still keeps most of its read-score. This is the **15%** voice.

#### `compute_reviewer_signal_score` → 0–1

No star column? Everyone gets **0.5** (neutral).

Otherwise map 1–5 stars onto 0–1 with `(rating - 1) / 4`. Missing ratings are filled with **3** first, so unreviewed stories sit in the middle, not at zero:

| Stars | Result |
|-------|--------|
| 1 | 0.00 |
| 2 | 0.25 |
| 3 / missing | 0.50 |
| 4 | 0.75 |
| 5 | 1.00 |

This is the **10%** voice. (`threshold` is accepted but not used here — labels already used 4 as “good” during training.)

#### `_transformer_weight`

New configs say `transformer: 0.50`. Old configs said `bert: 0.50`. Accept both.

#### `compute_quality_scores`

1. Read weights and scale `[0, 100]` from config (or use defaults 25/50/15/10).
2. Copy the spreadsheet.
3. If `baseline_proba` is missing, use **0.5 for every story**. Same for the transformer (new name → old `bert_proba` → 0.5).
4. Compute engagement and reviewer voices.
5. Mix:

```python
composite = (
    0.25 * baseline
  + 0.50 * transformer
  + 0.15 * engagement
  + 0.10 * reviewer
)
quality_score = composite * 100
```

6. Write each ingredient into its own column so you can audit a score in Excel (`baseline_proba`, `transformer_proba`, `bert_proba` alias, `engagement_score`, `reviewer_signal_score`).
7. `quality_rank` = dense rank, highest score = 1.
8. Return sorted best-first.

**Worked example** — a 5-star, most-popular story when ML probs were cleared to 0.5:

```
0.25×0.5  = 0.125
0.50×0.5  = 0.250
0.15×1.0  = 0.150
0.10×1.0  = 0.100
              -----
              0.625  → ×100 = 62.5
```

That matches “Stars Above” in the sample rankings: **62.5, rank 1**.

---

### 5.10 `src/report_pdf.py` — the printable booklet

This file does **not** change scores. It only draws pages from results the pipeline already computed.

**Public functions:**

| Function | What it does |
|----------|----------------|
| `generate_quality_report` | Build `quality_report.pdf` from in-memory results |
| `generate_report_from_output_dir` | Rebuild the PDF later from files already on disk |

**Pages it draws** (helpers named `_something_page`):

1. Title page — “StoryWeaver ML Quality Filtering Report” + timestamp
2. Dataset summary — labeled/unlabeled counts, class balance, languages
3. Scoring methodology — the 25/50/15/10 formula in words
4. Baseline cross-validation F1 bar chart
5. Model metrics table (accuracy, precision, recall, F1, ROC-AUC)
6. One confusion-matrix heatmap per model
7. Semi-supervised page (how many stories were pseudo-labeled)
8. Histogram of quality scores
9. Top stories by score
10. Lowest-ranked stories (review candidates)

`pipeline.py` calls `generate_quality_report` at the end. You can also regenerate the PDF later without retraining.

---

### 5.11 `lib/tasks/export_story_quality_data.rake` — the spreadsheet factory

Not Python. A Rails task that walks the `Story` table and writes a CSV.

Useful commands:

```bash
bundle exec rake ml:export_story_quality_data OUTPUT_PATH=ml_quality_filtering/data/export.csv
bundle exec rake ml:export_story_quality_data UNLABELED_ONLY=true
bundle exec rake ml:export_story_quality_data LANGUAGE_ID=2 LIMIT=5000
```

Each row includes title, language, full page text (HTML already sanitized), reviewer stars, reads, flags, and whether the story is a translation.

---

## 6. What to edit

| I want to change… | Open this file |
|-------------------|----------------|
| What “high quality” means (4 stars vs 3) | `config.yaml` → `labels.good_threshold` |
| How much each voice counts in the 0–100 score | `config.yaml` → `scoring.weights` |
| Which deep models to train / which is primary | `config.yaml` → `transformers` |
| How text is cleaned | `src/preprocessing.py` |
| How stories are loaded / labeled | `src/data_loader.py` |
| Word features, reads, flags, metadata | `src/features.py` |
| The three fast models | `src/baseline_models.py` |
| mBERT / XLM-RoBERTa training | `src/bert_model.py` |
| Guessing labels for unreviewed stories | `src/semi_supervised.py` |
| The final 0–100 formula | `src/quality_scorer.py` |
| The order of the whole run | `src/pipeline.py` |
| The PDF look | `src/report_pdf.py` |
| Getting stories out of StoryWeaver | `lib/tasks/export_story_quality_data.rake` |

---

## 7. How the two most important files talk

```
pipeline.py                         quality_scorer.py
───────────                         ─────────────────
prepares scoring_df
maybe has baseline_proba
maybe has transformer_proba
        │
        └──► compute_quality_scores(...)
                    │
                    ├── engagement from reads/flags
                    ├── reviewer from stars
                    ├── mix with weights
                    └── return ranked table
        │
        └──► save quality_rankings.csv
```

---

## 8. Quick summary

This code is a **pre-screening helper for a multilingual children’s story library**.

It learns from stories that people already rated, then gives every story a clear 0–100 quality score so reviewers can spend time where it matters most. It understands many languages, uses both quick models and deeper readers, and can still work on stories that have never been reviewed.

**Useful because:** humans stay in charge, but they no longer have to start from a giant unsorted pile. The assistant lines the books up — strongest first, weakest flagged for a closer look.

For the short beginner version of this story, see the [README](../README.md).
