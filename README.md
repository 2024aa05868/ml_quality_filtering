# Storylib Quality Filter — A Friendly Guide

This folder is a **story quality helper** for Stories, a library of children’s stories in many languages.

You do **not** need to be a programmer to understand what it does. Think of it as a careful assistant that reads stories, learns from human reviewers, and then suggests which stories look strong and which ones may need a second look.

---

## The Big Picture

**In real life:** Storylib has thousands of stories — English, Hindi, Tamil, Spanish, French, and many more. Human reviewers already give some stories star ratings (1 to 5 stars). But most stories never get a review. Checking every story by hand would take forever.

**Simple analogy:** Imagine a huge school library.

- A few books already have a teacher’s stamp: “excellent” or “needs work.”
- Most books have no stamp at all.
- You cannot hire enough teachers to read every book.

So you train a **smart library assistant**.

1. The assistant first studies the books that teachers already graded.
2. It learns patterns: clear writing, complete stories, and popular books tend to be “good”; messy, very short, or often-flagged books tend to be “weak.”
3. Then it walks the rest of the shelves and puts a **score from 0 to 100** on each book.
4. Librarians still make the final decision — the assistant only **sorts the pile** so people can start with the most important books.

That assistant is this code.

It does **not** replace reviewers. It helps them pre-screen stories at scale.

---

## The Architecture

The code is a **pipeline**: a line of workers, each doing one job, then handing the result to the next person.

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

### Who talks to whom?

| Part | Everyday job | Who it talks to |
|------|----------------|-----------------|
| **Data loader** | Opens a list of stories and marks which ones already have a teacher rating | Hands clean rows to the text cleaner |
| **Text cleaner** | Strips website tags and extra spaces so only the story words remain | Hands clean text to the feature builder |
| **Feature builder** | Notices word patterns, length, reading level, how often a story is read, and how often it is flagged | Hands a “report card” of numbers to the models |
| **Baseline models** | Three simple classifiers that give a first yes/no opinion: high quality or low quality | Send their confidence to the score mixer |
| **Transformer models** | Two multilingual readers (mBERT and XLM-RoBERTa) that understand many languages more deeply | Send a stronger opinion to the score mixer |
| **Semi-supervised helper** | Looks at stories with **no** rating and only keeps a guess when it is very confident | Expands the training pile carefully |
| **Quality scorer** | Mixes four signals into one score and ranks every story | Writes the final ranked list |
| **Evaluator / report** | Checks how often the models agreed with real reviewers | Saves a report so people can trust (or question) the results |

### How a story gets its final score

The mixer does **not** pick a winner. It blends four voices:

| Voice | Weight | In plain words |
|-------|--------|----------------|
| Fast classroom models | 25% | A quick first impression |
| Deeper language model (usually XLM-RoBERTa) | 50% | The main, more careful reader |
| Reader engagement | 15% | Popular stories score a bit higher; flagged stories lose points |
| Human reviewer stars | 10% | If a person already rated it, that still counts a little |

Then the mix is stretched onto a **0–100** scale, like a school grade.

**Rule of thumb for labels** (same idea Storylib already uses):

- **4 or 5 stars** → high quality
- **Below 4 stars** → low quality
- **No stars** → unreviewed (the helper may still score it)

---

## Step-by-Step Flow

Here is what happens from the moment someone starts the code until it finishes.

### 1. Someone gathers the stories

Stories are exported from Storylib into a spreadsheet (CSV). Each row is one story: title, language, the full text, how many times it was read, whether it was flagged, and — if a reviewer already looked at it — a star rating.

A tiny demo set of 10 stories is included so you can try the idea without the whole library.

### 2. The loader opens the file

It reads every row, fills in missing text with blanks, and drops stories that are too short to judge (fewer than about 10 words). If a story has a star rating, it converts that rating into a simple label: **high** or **low**.

### 3. The cleaner tidies the writing

Story pages often arrive with website formatting (bold tags, extra spaces, and so on). The cleaner peels that off, just like taking a book out of plastic wrap, so the models see the actual sentences.

### 4. Stories are split into two piles

- **Pile A — labeled:** a reviewer already gave stars. These are the “answer key.”
- **Pile B — unlabeled:** nobody reviewed them yet. These wait for later.

The code also writes a short summary: how many stories are in each pile, which languages appear, and how many are high vs low quality.

### 5. The fast models study Pile A

The feature builder turns each story into numbers:

- which words and short phrases appear
- word count, page count, reading level
- whether it is a translation
- how popular it is, and whether readers flagged it

Then three simple classroom-style models take a test:

1. **Logistic Regression** — a straight-line “yes or no” guess
2. **Naive Bayes** — a word-frequency guess
3. **Random Forest** — many small decision trees voting together

They practice on most of Pile A, then are checked on a held-out slice they have never seen. That check answers: “Would this assistant agree with a real reviewer?”

### 6. The deeper readers take a turn (if a computer with a GPU is available)

Two multilingual models read the same stories more carefully:

- **mBERT** — a well-known multilingual reader
- **XLM-RoBERTa** — usually the stronger one across languages, and the one used for the main score

If there is no GPU, this slower step can be skipped. The pipeline still works with the faster models.

### 7. Everyone is graded

The evaluator compares each model’s guesses with the real reviewer labels. It records simple report-card numbers (how often it was right, how often it missed, and a confusion grid of “said good but was weak” vs “said weak but was good”).

### 8. Unreviewed stories get a careful guess

If Pile B is not empty, the helper tries **self-training**:

1. Learn from the reviewed stories.
2. Look at an unreviewed story.
3. Only accept a label if the model is *very* sure (about 85% confident).
4. Repeat a few times.

This is like a student who only writes an answer when they are almost certain — they do not guess wildly.

### 9. Every story gets a 0–100 score

The score mixer blends the four voices described above. Stories are then **ranked**, best first.

A high score means: “This looks like a strong story — good writing signals, healthy reader interest, and/or a good review.”  
A low score means: “This may need a human look — short, messy, flagged, or similar to stories reviewers already marked weak.”

### 10. The results are saved

When the run finishes, you typically get:

| File | What a non-technical person can do with it |
|------|--------------------------------------------|
| `quality_rankings.csv` | Open in Excel or Google Sheets. Sort by score. See which stories to review first. |
| `data_summary.json` | A tiny count of how many stories were labeled, unlabeled, and in each language. |
| `evaluation_report.json` | How well the models matched human reviewers. |
| `quality_report.pdf` | A printable summary with charts, top stories, and lowest-ranked stories. |

The Google Colab notebook in this folder can also draw simple charts: model grades, high vs low counts, and a bar chart of scores (green around 60+, red below).

---

## Quick Summary

This code is a **pre-screening helper for a multilingual children’s story library**.

It learns from stories that people already rated, then gives every story a clear 0–100 quality score so reviewers can spend time where it matters most. It understands many languages, uses both quick models and deeper readers, and can still work on stories that have never been reviewed.

**Useful because:** humans stay in charge, but they no longer have to start from a giant unsorted pile. The assistant lines the books up — strongest first, weakest flagged for a closer look.
