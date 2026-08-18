# Release Readiness Dashboard

[![Quality Checks](https://github.com/Dyremoon/release-readiness-demo/actions/workflows/quality-and-pages.yml/badge.svg)](https://github.com/Dyremoon/release-readiness-demo/actions/workflows/quality-and-pages.yml)

[![Live Demo](https://img.shields.io/badge/live_demo-open-6d8cff)](https://dyremoon.github.io/release-readiness-demo/)

**[Open the live demo](https://dyremoon.github.io/release-readiness-demo/)** 

**[View the automated test report](https://dyremoon.github.io/release-readiness-demo/test-report/)**

![Release Readiness Dashboard](assets/dashboard-preview.png)

# Release Readiness Demo

**[View on GitHub](https://github.com/Dyremoon/release-readiness-demo)** — an automated regression suite that tests a live website end to end, with a CI/CD pipeline running the full suite on every commit and on a daily schedule.

Built by [Dillon Olivi](https://www.dillonolivi-gamedesignportfolio.com/) · [GitHub](https://github.com/Dyremoon)

---

## What this is

An automated test framework built to check that a real website (my own portfolio site) actually works, every link loads, no broken images, key content stays intact, without a human having to click through it manually after every change.

## What this demonstrates

- **Test automation framework design** — a Page Object Model structure (see `tests/pages/`), the standard pattern for maintainable UI test suites, not a pile of one-off scripts
- **CI/CD pipeline ownership** — GitHub Actions runs the full suite automatically on every push, plus once a day on a schedule, so regressions get caught even when nobody's actively committing code
- **Real regression thinking, not just happy-path testing** — includes a content-level regression check (a specific warning message on one page) that would silently disappear in a CMS redesign if nothing were watching for it
- **Reporting, not just pass/fail** — generates an HTML test report as a build artifact on every run

## Stack

Python · Pytest · Playwright · GitHub Actions

## Related projects

- [steam-dashboard](https://github.com/Dyremoon/steam-dashboard) — full-stack app with a deployed backend and third-party API integration

---

## Architecture

- **`tests/pages/`** — Page Object Model classes, each page's selectors and actions live in one place, so a markup change means fixing one file, not every test
- **`tests/test_navigation.py`** — nav link and broken-image checks, parametrized across every link from a single dictionary
- **`tests/test_content.py`** — a real content regression check, not just structural checks
- **`.github/workflows/tests.yml`** — runs on push, pull request, and a daily schedule, uploads the HTML report as a build artifact

## Running it locally

```bash
pip install -r requirements.txt
playwright install --with-deps chromium
pytest -v
```

An HTML report is generated at `reports/report.html` after each run.

## A note on AI assistance

I used Claude to help scaffold the initial Page Object Model structure and the GitHub Actions workflow syntax. I wrote and verified the actual test assertions and selectors myself against the live site, and I decided what was worth testing, the content regression check came from knowing my own site's content, not from a template.

## What I'd add next

- Visual regression testing (screenshot diffing) for image-heavy pages
- API-level tests if the site ever exposes endpoints directly
