# AI Engineering Academy

A zero-dependency, personal study tracker for the 36-unit Applied AI Engineering curriculum. Work through nine phases, build nine portfolio projects, record hours and track credentials.

## Start studying

1. Open `index.html` in a browser. No server, login, account, package installation or API keys are required.
2. Set **Weekly target** and choose whether to include certification prep. The plan defaults to 25 hours/week, 324 curriculum hours + optional 90-hour certification allowance.
3. Open the next lesson, complete the training, implementation and mastery checks. Record your notes and study sessions. Use the Kanban board to drag cards between To do, In progress, Review and Done (or use the card status selector). Done requires confirmation and is synchronized with the other views; projects require at least 80/100. Filter by type or phase. Selected/earned credentials are shown.
4. Review each project's requirements and acceptance criteria; record score/evidence before marking complete.
5. Track selected certifications and verify current fees/eligibility before booking.

Progress stays in this browser's local storage. It does not sync to GitHub or another device. Export a JSON backup regularly and import it on another browser. In browsers that restrict local storage for local files, run `python3 -m http.server 8000` from this folder and open http://localhost:8000. Exported files can contain study notes, so keep private unless you intend to share.

## Add to your own GitHub repository

Create an empty repository named `ai-engineering-academy` on GitHub. In this extracted folder:

```bash
git init
git add .
git commit -m "Add AI engineering curriculum and study tracker"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/ai-engineering-academy.git
git push -u origin main
```

Replace YOUR_USERNAME. Use proper GitHub authentication if prompted; never embed a token in a command or file. To publish the static dashboard, enable Pages in the repository's Settings → Pages and select Deploy from a branch, main, / (root). Pages availability depends on repository visibility/plan. Alternatively keep it private and open index.html locally. A public repo exposes the curriculum and any files you commit, so do not commit employer information, credentials or personal study backups.

## GitHub-native workflow

- [Full curriculum](CURRICULUM.md): all lesson plans, free training links and certification research.
- [Progress checklist](PROGRESS.md): plain Markdown fallback, edit and commit progress manually.
- [Project briefs](projects/): one directory per portfolio project with acceptance requirements and evidence placeholders.
- Use the supplied lesson/project issue templates to create milestone issues if you want to track progress in GitHub Projects.
- `curriculum.json` is the structured curriculum included in the dashboard. The HTML embeds a copy so that it works offline from a file. If changing the data, update both (or use the provided regeneration script).

The dashboard tracks your evidence, not external course completions automatically. The 36 numbered units are each designed for nine hours and can be completed faster, depending on mastery. Certificate prep is separate from curriculum completion. All costs are estimates captured December 2026; check providers before booking.

## Development

Static HTML, CSS and vanilla JavaScript. No external frontend dependencies. Run the included data and logic test with Node.js:

```bash
node tests/static.mjs
```

For full browser interaction tests, install Python Playwright and a working Chromium browser, then run:

```bash
python tests/smoke.py
```

The test launches a local-file dashboard, checks lessons, logging, progress persistence, projects and certificate selection. To refresh embedded data after editing curriculum.json, run `python tools/refresh_data.py`.
