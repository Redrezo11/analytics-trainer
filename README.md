# Analytics Type Trainer

A Quizlet-style flashcard and quiz app for drilling the **four types of learning analytics** — Descriptive, Diagnostic, Predictive, Prescriptive — built specifically for WGU OEX Assessment & Learning Analytics exam prep.

## Features

- **Flashcards** — 60+ cards covering signature verbs, purpose-clause patterns, ambiguous-verb traps, and full OA-style scenarios. Filter by analytics type or category. Click to flip, arrow keys to navigate, space to flip.
- **Quiz** — Randomized multiple-choice quizzes (10 / 20 / 40 questions). Tracks correct/incorrect per analytics type. Shows explanation after each answer. Best score saved to local browser storage.
- **Reference** — Full cheat sheet of signature verbs, phrasings, the ambiguous-verb trap table, and the 5-step decision procedure.

## Publishing on GitHub Pages

Three steps:

### 1. Create a GitHub repo

- Go to [github.com/new](https://github.com/new)
- Name it whatever you want (e.g. `analytics-trainer`)
- Make it **Public** (free GitHub Pages requires public for personal accounts)
- Click **Create repository**

### 2. Upload the file

Easiest path — drag-and-drop in the browser:
- On the new repo page, click **uploading an existing file**
- Drag `index.html` into the drop zone
- Click **Commit changes**

Or via command line:
```bash
git clone https://github.com/YOUR_USERNAME/analytics-trainer.git
cd analytics-trainer
# copy index.html into this folder
git add index.html
git commit -m "Add analytics trainer"
git push
```

### 3. Enable GitHub Pages

- In the repo, click **Settings** (top right)
- In the left sidebar, click **Pages**
- Under **Source**, select branch `main` and folder `/ (root)`
- Click **Save**
- Wait ~30 seconds, then refresh — the page will show your live URL

Your site will be at: `https://YOUR_USERNAME.github.io/analytics-trainer/`

## Local Use

You can also just open `index.html` directly in a browser — no server required.

## Customizing the Card Deck

All cards live in the `CARDS` array near the top of the `<script>` section in `index.html`. Each card has:

```javascript
{
  front: "the phrase or scenario shown on the card",
  type: "descriptive" | "diagnostic" | "predictive" | "prescriptive",
  category: "verb" | "phrase" | "ambiguous" | "scenario",
  explanation: "Why this is the answer. HTML allowed for <strong> emphasis."
}
```

Add or edit entries directly — no build step, just refresh the browser.

## Keyboard Shortcuts (Flashcard Mode)

- `←` Previous card
- `→` Next card
- `Space` Flip current card

## License

Free to use, modify, fork. Built for studying.
