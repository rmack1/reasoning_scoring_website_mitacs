# Reasoning Coder

A single-file, no-backend scoring tool for reasoning data across the High Preference and
Low Preference/Control stories. Everything runs client-side — data is stored in
`localStorage`, export CSV/JSON when ready. This is a separate site from your other
coders — set it up as its own GitHub repo with its own Pages URL.

## What you enter on screen

- **Participant ID**, **Control Participant ID** (linked to the participant, not a separate record)
- **Comments — anything the child said about AI**: one free-text note per participant
- **Pre-test Manipulation (this child)**: the child's own pre-test answers shown as a reference
  while scoring (see below)

For each story (**High Preference Story**, **Low Preference / Control Story**):
- **Story Enjoyment** (1–5), followed by a **Yes/No**: "Did the child say they like this story because they share
  the same things with the character (e.g., interests, appearance, experiences)?"
- **Character Similarity** (1–5), followed by its own **Yes/No**: "Did the child say they feel similar to the
  character because they share the same things (e.g., interests, appearance, experiences)?"
  (Click a selected Yes/No again to clear it.)
- **Positive Reasons** and **Negative Reasons**, each with a **Total Number of Reasons**
- **Both stories** have the same Plot Reasons checklist (Favourite event 1/2/3) and Character Reasons checklist
  (Favourite color, outfit, food, animal, Hair color, Eye color) under each of Positive and Negative Reasons.
  Each box shows the answers pasted for **that story** (e.g. "Favourite color: Green"; see "Screen-only helpers" below).
  - **High Preference story:** these checks are exported (relevant/irrelevant counts, proportions and 1/0 flags).
  - **Control story:** the checklist is **for marking only**. It is not exported, so the control story's exported rows are the same as before.

No sums or formulas are shown on screen — the counting happens in the background and appears in the CSV.

## Screen-only helpers (not part of the exported data)

These only make data entry easier. They never change either exported CSV, which is exactly the same as before.

- **Story Order** (in Participant Details): choose *High Preference → Control* or *Control → High Preference*. The two story
  sections appear in that order on screen. Exported rows always keep the same order and the order itself is not exported.
- **Paste pre-test answers (one area per story)**: above each story there is its own paste area — one for the High Preference
  story and one for the control story — because the control character's favourites are different. Copy a row from your sheet
  and paste it in this order: favourite event 1, event 2, event 3, favourite color, outfit, food, animal, hair color, eye color
  (tab-separated, as copied from a spreadsheet). If you copy the header row as well, columns are matched by their names instead
  (e.g. "fav color", "Hair Colour", "Event 2"). Click **Use as checklist options**: that story's checklist boxes then read
  e.g. "Favourite color: Green". Each story only ever shows the answers pasted for it.
  Pasting again updates only the values you paste; **Clear pasted options** removes that story's values.
  The exports still use the original names (`favourite_event1`, `favourite_color`, …). Pasted values are never written to the CSVs.
  - If nothing is pasted for the High Preference story, its boxes fall back to whatever was typed in the
    "Pre-test Manipulation (this child)" panel (which still feeds the pre-test CSV exactly as before).
    The control story never uses that panel.
  - Each paste area moves together with its story when you change Story Order.

## Pre-test manipulation (typed in per child)

When you load a participant, the **Pre-test Manipulation (this child)** panel lets you type their
pre-test answers (favourite events, color, outfit, food, animal, hair color, eye color). It's a reference
while scoring the High Preference story, and the answers download as their own CSV (see Export below).
Clearing a participant's scoring data does **not** delete their pre-test answers.

## Export — two separate CSV files

The Export panel has two groups of buttons, each with "This participant" and "ALL participants":

1. **Reasoning data** — everything except the pre-test manipulation (described next).
2. **Pre-test manipulation data** — one row per participant (`participant_id, favourite_event1, … , favourite_animal, hair_color, eye_color`).
   "ALL participants" includes everyone who has scoring data or pre-test answers.

## Reasoning CSV — long form (one measurement per row)

Same shape as the meaning data: every row is a single measurement, with the answer in `value`.

`participant_id, control_participant_id, condition, valence, question_type, value`

| Column | Meaning |
|---|---|
| `participant_id` | participant ID |
| `control_participant_id` | linked control ID |
| `condition` | `high_preference` or `control` (blank on participant-level rows) |
| `valence` | `positive` or `negative` for count/checklist rows; blank for story-level and participant-level rows |
| `question_type` | which measure the row holds (list below) |
| `value` | the score / count / 1-0 / text |

`question_type` values:

| `question_type` | `valence` | Rows written for | `value` |
|---|---|---|---|
| `enjoyment` | blank | both stories | rating 1–5 |
| `enjoyment_shared_things` | blank | both stories | 1 = Yes, 0 = No, blank = unanswered |
| `similarity` | blank | both stories | rating 1–5 |
| `similarity_shared_things` | blank | both stories | 1 = Yes, 0 = No, blank = unanswered |
| `total_count` | positive / negative | both stories | the Total Number of Reasons you entered |
| `relevant_count` | positive / negative | high preference only | number of checklist items checked |
| `irrelevant_count` | positive / negative | high preference only | `total_count − relevant_count` |
| `relevant_proportion` | positive / negative | high preference only | `relevant_count / total_count`, 2 decimals |
| `irrelevant_proportion` | positive / negative | high preference only | `irrelevant_count / total_count`, 2 decimals |
| `favourite_event1` … `eye_color` (incl. `favourite_animal`) | positive / negative | high preference only | 1 = checked, 0 = not checked |
| `comments_ai` | blank | once per participant | the free-text AI comment |

Notes:
- Relevance isn't exported for the control story (its on-screen checklist is for marking only), so there are simply **no** `relevant_*`, `irrelevant_*` or checklist rows for it.
- Anything you haven't entered yet is written as a blank `value` (not 0).
- That's about 39 rows per participant. To get one row per story × valence back, filter or pivot on `question_type` in Excel, R or Python.
- The **pre-test manipulation CSV** is a separate file and is still one row per participant.

## Adding more checklist items

Open `index.html`, find `PLOT_ITEMS` / `CHARACTER_ITEMS` near the top of the `<script>` section and add
a `{ label: "...", key: "..." }` entry. `label` is shown on screen; `key` becomes the CSV column
(and the pre-test CSV column).

## Publishing to GitHub Pages

1. Create a new GitHub repo (e.g. `reasoning-coder`), or open your existing one.
2. Add / replace `index.html`.
3. In the repo settings, enable **GitHub Pages** for the `main` branch (root folder).
4. Your tool will be live at `https://<your-username>.github.io/<repo-name>/`

## Notes

- Data lives only in the browser tied to the exact URL you use — always enter data through
  your one published GitHub Pages link, not downloaded local copies of the file.
- **Download full backup (JSON)** now includes the pre-test answers too. Older backups still restore fine.
- The "Participants saved in this browser" panel shows which participant IDs are stored.
