# Release Readiness Dashboard

A release-readiness application that combines backend logic, automated testing, and CI/CD to determine whether a build is safe to deploy.

**Live Demo:** [dyremoon.github.io/release-readiness-demo](https://dyremoon.github.io/release-readiness-demo/)
**Repository:** [github.com/Dyremoon/release-readiness-demo](https://github.com/Dyremoon/release-readiness-demo)

## Overview

This project models a real release-quality workflow. The application evaluates automated test results and unresolved critical defects, then determines whether a release should be blocked or approved for deployment.

I built it to demonstrate how backend development, test automation, and CI/CD can work together in a maintainable release workflow.

## Engineering highlights

* Built a Node.js REST API for release state and test-result updates
* Created reusable JavaScript business logic shared across the frontend and backend
* Implemented unit, API, and Playwright browser tests
* Added request validation and error handling
* Configured GitHub Actions to run automated checks on every change
* Published automated test reports
* Deployed the application through GitHub Pages after successful validation
* Used Git-based development workflows throughout

## Tech stack

* JavaScript
* Node.js
* REST APIs
* HTML / CSS
* Playwright
* GitHub Actions
* GitHub Pages

## Testing

The project uses multiple layers of automated testing:

**Unit tests**
Validate release rules and pass-rate calculations.

**API tests**
Verify backend responses, updates, and invalid request handling.

**Browser tests**
Validate the full release workflow through the user interface with Playwright.

This approach provides coverage at the logic, service, and user-experience levels.

## CI/CD

GitHub Actions automatically installs dependencies, runs the automated test suite, generates test artifacts, and validates the application before deployment.

A failed test prevents the workflow from completing successfully, helping catch regressions before they reach the deployed application.

## Project structure

```text
src/
  public/
    index.html
    styles.css
    app.js
    release-logic.js
  server.js
tests/
  unit/
  api/
  ui/
.github/
  workflows/
    quality-and-pages.yml
```

## What I'd add next

* Integration with a real issue tracker instead of a simulated defect status
* Expanded test coverage for additional failure scenarios
* Historical tracking of past release decisions

## About

Built by **Dillon Olivi** as part of my software engineering portfolio, with a focus on backend development, automation, reliable systems, and software quality.
