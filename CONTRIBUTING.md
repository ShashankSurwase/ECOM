# Contributing

Thanks for your interest! This repository is a **portfolio showcase** — the write-ups describe production systems, while any code and data included here are **illustrative demos on synthetic data only**.

## Ways to contribute
- **Issues** — spotted a typo, a broken link, or an unclear explanation? Open an issue.
- **Discussions / feedback** — suggestions on architecture, documentation, or presentation are welcome.
- **Pull requests** — for doc fixes and demo-code improvements.

## Ground rules
1. **No confidential data.** Never add real client names, credentials, production SQL, or client datasets. Synthetic/sample data only.
2. **Keep it documented.** Any new demo should ship with a short README note explaining what it shows.
3. **Conventional style.** Follow the existing folder structure and Markdown conventions.

## Workflow
```bash
git checkout -b feature/your-change
# make your change
git commit -m "docs: clarify architecture section"
git push origin feature/your-change
# open a Pull Request against main
```

## Branch strategy
- `main` — stable, published.
- `develop` — integration branch.
- `feature/*` — individual changes.
