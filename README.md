# Can you prime someone to be worse at recognizing AI?

A self-contained web experiment. A participant judges images as real or
AI-generated, goes through a block of feedback training where the proportion of
AI images is secretly rigged, and then judges a fresh balanced set. The question
is whether the rigged block shifts their bias and costs them accuracy.

The frontend is plain HTML, CSS and JavaScript with no build step. A companion
backend stores completed sessions centrally; the frontend also keeps a browser
copy.

## Running it

Any static file server works:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

When the backend is running on the same host at port 3000, the frontend
automatically uploads each completed session to it. Without the backend,
sessions remain in the browser. Opening `index.html` directly from disk also
works in browser-only mode.

To deploy, upload the whole folder to any static host (GitHub Pages, Netlify,
a university web space).

## Study flow

| Screen | What happens |
| --- | --- |
| P1 | Welcome and consent, with a cover story that avoids the real hypothesis |
| P2 | Age, gender, education, prior exposure to AI images, confidence |
| P3 | Baseline: 20 images, 50% AI, **no feedback** |
| P4 | Training: 20 images with full-screen correct/wrong feedback, at a rigged 25%, 50% or 75% AI rate |
| P5 | Post-test: 20 images, 50% AI, no feedback — identical to P3 |
| P6 | Exit questionnaire, then a full debrief explaining the deception |

P3 and P5 are run by the same code path with feedback switched off, so the only
difference between the pre- and post-test is what happened in between.

Participants answer with the on-screen buttons, or with **←** for AI-generated
and **→** for real photo.

## Stimulus design

A **bucket** is one scene in three versions: the original photograph, a ChatGPT
version and a Gemini version. Trials draw one version per bucket, and each
bucket is used **at most once per session** — showing someone two versions of
the same scene would give the answer away and contaminate the comparison.

Buckets are drawn round-robin across the four categories (faces, landscapes,
interiors, objects), so every block stays balanced. Within the AI trials,
ChatGPT and Gemini are split evenly. The trial order is reshuffled until no
answer repeats more than three times in a row.

A full session needs 60 buckets in the between-subjects design, or 100 in the
within-subjects design.

## Swapping in the real photos

The site currently generates placeholder scenes so the whole flow is testable
before any photography exists. To go live:

1. Put the files in `Photos/`, using the same filename for the three versions
   of a bucket:

   ```
   Photos/real/faces-001.jpg
   Photos/chatgpt/faces-001.jpg
   Photos/gemini/faces-001.jpg
   ```

2. Fill in the per-category counts in `js/photo-manifest.js`.
3. Set `useDummyStimuli: false` in `js/config.js`.

If the filenames do not fit that pattern, replace `build()` in
`js/photo-manifest.js` with anything that returns the same array shape.

## Configuration

Everything tunable lives in `js/config.js`:

- `trials` — images per block (20 / 20 / 20 by default)
- `primingDesign` — `'between'` gives each participant one randomly assigned
  ratio; `'within'` runs all three blocks per participant in random order
- `primingRatios` — the AI proportions used in training
- `feedbackMs`, `interTrialMs`, `responseLockoutMs` — timings
- `uploadEndpoint` — defaults to the current host on port 3000; change it to
  point at another data-collection API
- `showResultsToParticipant`, `allowSelfExport` — what the debrief screen offers

The default is **between-subjects**, because running all three ratios inside one
participant lets each block wash out the previous one. Switch to `'within'` if
you would rather trade that off for statistical power.

### URL parameters for piloting

- `?trials=5` — short blocks
- `?ratio=0.75` — force a training condition
- `?design=within` — override the design
- `?debug=1` — log trial construction and label placeholder images

## Data

Completed sessions are kept in `localStorage` and uploaded to the backend when
available. If a previous participant's session is still on the device it is
archived rather than overwritten. Deleting the browser copy does not delete a
session already uploaded to the server.

Each trial row records the phase, block and its rigged ratio, the bucket,
category and variant shown, the response, whether it was correct, the reaction
time in milliseconds, and whether the answer came from the keyboard or a click.
Tab-switching during a block is logged as an event so inattentive sessions can
be filtered out.

### CSV variable legend

The participant download and backend `/export.csv` use the same columns. Each
row is one trial; participant-level fields repeat on each row. Empty cells mean
the value is not applicable (for example, `block` outside training).

| Column | Meaning |
| --- | --- |
| `participantId` | Random participant/session code. |
| `seed` | Random seed used to reproduce the session's trial allocation and order. |
| `design` | Assignment design: `between` assigns one training ratio per participant; `within` assigns all configured ratios to each participant. |
| `assignedRatios` | Training AI proportions assigned to this participant, as fractions separated by `|` (for example, `0.2|0.5|0.8`). |
| `phase` | Trial phase: `baseline`, `priming` (training), or `posttest`. |
| `block` | Zero-based training-block number; empty for baseline and posttest. |
| `blockRatio` | Target fraction of AI images in that phase/block's regular trials (for example, `0.2` means 20%). Attention checks are additional trials. |
| `index` | Zero-based trial position within its phase/block, including any attention check. |
| `bucketId` | Scene/bucket identifier; attention checks use IDs such as `attention-01`. |
| `category` | Stimulus category (`faces`, `landscape`, `interior`, `object`, or `attention`). |
| `variant` | Image version: `real`, `chatgpt`, `gemini`, or `attention`. |
| `isAI` | Whether the shown image is AI-generated (`true`/`false`). |
| `isAttentionCheck` | Whether this row is an attention-check trial (`true`/`false`). |
| `attentionPassed` | `true`/`false` for attention checks; empty for other trials. A check passes when the response classifies its AI image as AI. |
| `rating` | Participant's 1–4 choice: 1 = definitely real, 2 = most likely real, 3 = most likely AI, 4 = definitely AI. |
| `response` | Binary classification derived from `rating`: 1–2 = `real`; 3–4 = `ai`. |
| `correct` | Whether `response` matches the image's true class (`isAI`). |
| `rtMs` | Response time in milliseconds, from image display to answer. |
| `inputMethod` | How the answer was entered: `key` or `click` (including touch). |
| `feedbackShown` | Whether correctness feedback was shown for this trial (`true`/`false`). |
| `t` | UTC ISO-8601 timestamp when the trial response was recorded. |

Demographics, questionnaire answers, and session/environment details are in the
JSON session export, not in the trial CSV.

At the end the participant can download their own data as JSON or CSV, or wipe
it. To collect from a shared device, run this in the browser console:

```js
RAI.store.exportAll()   // every session on this device, as CSV + JSON
```

For a real deployment, point `uploadEndpoint` at your own collector so data does
not depend on the participant's browser.

## Ethics notes

The study uses mild deception: participants are not told that the AI proportion
in the training block is manipulated. No feedback is ever false — every
correct/wrong screen reflects the true label. The debrief explains the
manipulation in full and offers deletion afterwards. Check the consent text in
`js/screens/welcome.js` and the debrief in `js/screens/debrief.js` against your
own ethics board's requirements before running anyone through it.

## Layout

```
index.html
css/styles.css
js/
  config.js            study settings and URL overrides
  rng.js               seeded RNG, so any session can be reconstructed
  photo-manifest.js    where the real photos are declared
  dummy-images.js      placeholder scene generator
  stimuli.js           bucket allocation and trial construction
  store.js             session record, persistence, export
  ui.js                DOM helpers, progress bar, feedback overlay
  app.js               flow controller
  screens/             one file per screen
Photos/                real/, chatgpt/, gemini/
```
