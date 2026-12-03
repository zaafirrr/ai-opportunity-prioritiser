# AI Opportunity Prioritiser

A simple web app that helps teams evaluate and prioritise ideas for AI and automation work. You describe an idea, the app suggests a RICE score and explains how it worked each number out, you can edit anything, and the ideas are ranked so it is clear what to do first.

**Live demo:** https://zaafirrr.github.io/ai-opportunity-prioritiser/

## Who it is for

Teams that have more AI or automation ideas than time, and need a clear, explainable way to decide which to start with. No technical knowledge is needed to use it.

## How to use it

1. **Describe your idea.** Give it a name, an owner and a few sentences about what it would do. Open "Add more detail" for audience size and data readiness if you know them.
2. **Check the suggested score.** The app estimates four numbers and explains each one. Change anything that looks wrong.
3. **Save and read the ranking.** Each idea gets a priority score and a plain English verdict such as Do first, Big bet or Hold.

## How scoring works (RICE)

| Factor | Meaning |
|---|---|
| **Reach** | How many people will use or benefit each quarter |
| **Impact** | How much it improves things for each person (Minimal to Massive) |
| **Confidence** | How sure we are about the estimates |
| **Effort** | How much work it takes to build and roll out, in person months |

**Priority score = Reach × Impact × Confidence ÷ Effort.** A higher score means do it sooner.

### Verdicts

| Verdict | Meaning |
|---|---|
| Do first | Best value for the effort |
| Plan next | Good, once the top ideas are underway |
| Big bet | High value but high effort, so consider a small pilot |
| Hold | Fix data access or quality first |
| Later / Skip for now | Lower priority at the moment |

## Features

- Suggested RICE score with a written reason for each number
- Every suggestion can be edited before saving, and edited values are marked
- Certainty meters that show which suggestions are least reliable and should be checked first
- Plain language inputs such as "Team" or "About 2 months" instead of raw numbers
- Verdict and one line explanation for every idea
- Ranking table with search, data readiness filter and four sort options
- Impact and effort map showing where each idea sits
- Edit or remove saved ideas, with undo on removal
- Export to CSV
- Light and dark theme
- Works on desktop and phone, with accessible labels and keyboard support

## How the suggestions are produced

The analysis runs in the browser using simple rules, not a machine learning model:

- **Reach** comes from the audience size selected, a number in the "who would use it" text, or wording such as "all staff" or "team".
- **Impact** comes from value terms (for example risk, compliance, hours, automate) found in the description.
- **Confidence** depends on data readiness and how detailed the description is.
- **Effort** starts from a baseline and rises for complexity terms (integration, sensitive data) and falls for simplifying terms (off the shelf, template).

Each suggestion shows the evidence it used, so the score is explainable rather than a black box. The user always makes the final decision.

## Built with

- HTML, CSS and JavaScript in a single file, with no frameworks, server or database
- Browser local storage to save ideas on the user's own device

## Running it

Open `index.html` in any modern browser. Nothing needs to be installed.

## Deploying (GitHub Pages)

1. Upload `index.html` to a public repository.
2. Go to **Settings**, then **Pages**, choose **Deploy from a branch**, select **main** and **/ (root)**, and save.
3. The site appears at `https://<username>.github.io/<repository>/` after a minute or two.

## Limitations

- The suggestions are rule based, so a short or vague description gives low confidence estimates. The certainty meters flag these.
- Data is stored per browser, so it is not shared between users or devices. Use Export CSV to share results.
- Do not enter sensitive or personal information. Use example ideas only.

## Possible next steps

- Connect a language model for deeper analysis of each idea
- Import ideas from CSV or Excel
- Compare two or three ideas side by side
- Add status tracking (Idea, Assessed, Approved, In build)
- Add responsible AI flags, such as personal data or automated decisions
- Shared storage so teams can work on one list

## About this project

Built as a coursework project using an AI assisted ("vibe coding") approach. The requirements, testing and decisions were mine, and an AI assistant helped write and refine the code. The app was tested in a headless browser for the main flows: submit, review, edit, save, search, remove and undo, and form validation.

## Feedback

Testers are welcome. Please note what was unclear, what you would change, and whether the score explanations made sense.
