# Playwright testing and QA workflow

This page documents the current Playwright suite and a GitHub workflow for coordinating manual and automation QA for the Email Signature Generator.

## At a glance

- Playwright config: [`playwright.config.js`](../playwright.config.js)
- Test files: [`tests/`](../tests/)
- CI workflow: [`.github/workflows/playwright.yml`](../.github/workflows/playwright.yml)
- Node.js requirement: 20.19 or later
- Browser projects: Chromium, Firefox, and WebKit
- Local app URL: `http://127.0.0.1:5173`

The config starts the Vite development server for each run. CI runs the suite on pushes to and pull requests targeting `main` or `develop`; it uploads the HTML report as a 30-day artifact.

## Current test coverage

Tests are grouped by feature:

| Directory | Intended coverage |
| --- | --- |
| `tests/01-authentication/` | Access restrictions and login |
| `tests/02-signature-form/` | Form display, required fields, validation, and submission |
| `tests/03-signature-preview/` | Preview updates, signature content, logo, and layout |
| `tests/04-signature-actions/` | Copy, download, and regeneration |
| `tests/05-accessibility-and-ui/` | Theme, transparent background, responsive layout, and accessibility |
| `tests/06-end-to-end/` | Complete generation and export workflow |

**Coverage status:** The form display, required fields, field validation, and form submission tests currently run. Several specs in the other feature areas use `test.describe.skip` and empty test bodies; those are planned scenarios, not passing coverage. In particular, confirm the product's access model before implementing authentication tests. Do not report a skipped scenario as verified.

## Run tests locally

From the repository root:

```bash
npm ci
npx playwright install
npm test
```

Run one file, one browser, or open the generated HTML report:

```bash
npx playwright test tests/02-signature-form/2.2-field-validation.spec.js
npx playwright test --project=chromium
npm run test:show-report
```

If browser system dependencies are missing on Linux, install them with `npx playwright install --with-deps`. The CI workflow does this automatically.

Useful commands for investigating failures:

```bash
npx playwright test --list
npx playwright test --debug
```

CI uses retries and one worker; local runs use the config's default worker count and no retries. The HTML report is uploaded as the `playwright-report` artifact after test failures, unless the workflow is cancelled before the upload step.

## Writing and maintaining automation

1. Add or update a spec in the directory for the feature being tested. Name it consistently with its numbered feature, for example `2.4-phone-validation.spec.js`.
2. Write a short test title describing an observable behavior, not an implementation detail.
3. Use Playwright role, label, and text locators where possible. Assert visible outcomes and generated content, not just that an action completed.
4. Keep test data deterministic. Reuse helpers and fixtures in `tests/fixtures/` where they fit.
5. Verify the test passes locally, then run the relevant browser projects and `npm test` before marking automation work complete.
6. Remove `test.skip`/`test.describe.skip` only when the scenario is implemented and its acceptance criteria are satisfied. Never replace a real failing assertion with a skip to make CI green.

For browser-specific behavior, run the relevant test against Chromium, Firefox, and WebKit. If there is a justified browser limitation, document it in the QA issue rather than silently dropping coverage.

## Manual QA checklist

Manual QA complements automation; it does not turn skipped Playwright tests into automated coverage.

- Verify the complete happy path with valid Griffin company details.
- Check required fields, invalid email/domain and phone values, whitespace, and the error text.
- Check preview content against entered values, including long names and job titles.
- Check copy and download results, then edit details and confirm regenerated output uses the new values.
- Check keyboard-only navigation, visible focus, accessible names, and associated validation errors.
- Check supported desktop, tablet, and mobile widths and both themes if the feature is available.
- Check the exported signature in the target email clients if email-client rendering is in scope.
- Record browser/version, viewport/device, app version or commit, steps, expected and actual results, and evidence. Do not include real personal information in screenshots or test data.

## Issue titles and labels

GitHub calls these **labels** (not tags). Create the labels in the repository before relying on the issue forms to apply them:

| Label | Suggested color | Use |
| --- | --- | --- |
| `qa` | `#5319e7` | Shared QA work |
| `manual-qa` | `#1d76db` | Human exploratory, usability, and regression testing |
| `automation-qa` | `#0e8a16` | Playwright coverage and automation maintenance |
| `playwright` | `#006b75` | Work specifically involving Playwright |
| `bug` | `#d73a4a` | Reproducible product defect |
| `regression` | `#fbca04` | Previously working behavior that has broken |
| `accessibility` | `#c2e0c6` | Accessibility testing or defects |

Suggested priority labels for the project are `priority:P0`, `priority:P1`, `priority:P2`, and `priority:P3` (highest to lowest). Agree on the team's response expectations before applying them.

Issue forms are provided under `.github/ISSUE_TEMPLATE/`. Their title prefixes are:

- **Manual QA:** `[Manual QA] Verify <feature or release>`
- **Automation QA:** `[Automation QA] Add Playwright coverage for <scenario>`
- **Defect found during QA:** `[Bug] <observable problem> in <feature>`

Use one issue per testable feature or scenario. Put reproducible defects in a separate bug issue and link it to the QA task.

## Create a GitHub Project for QA

1. In the repository, open **Projects** and select **New project**. Choose a **Board** view and name it `Email Signature QA`.
2. Add the repository as a source and include the manual QA and automation QA issues. Keep the project scoped to QA work; link feature or bug issues rather than duplicating them.
3. Configure a **Status** field with `Backlog`, `Ready`, `In progress`, `In review`, and `Done`. Use the status field to show workflow, not test result.
4. Add a **Priority** single-select field (`P0` through `P3`) and a **QA type** single-select field (`Manual`, `Automation`, `Both`).
5. Create useful saved views: a board grouped by Status, a manual QA table filtered to QA type `Manual` or `Both`, and an automation table filtered to `Automation` or `Both`.
6. Triage new work into `Backlog`; move it to `Ready` only when acceptance criteria and a target build are available. Assign a team member, add the target milestone/release, and set the priority.
7. During execution, record the tested commit/build and browser/device details in the issue. Link any bugs found. Close the QA issue only after the recorded acceptance criteria are met; for automation, require the relevant test to pass in CI.
8. Review the board at release time. A green CI run only verifies enabled automated tests; manually verify any uncovered or explicitly skipped scenarios.

Project availability and automation options depend on repository permissions and the organization's GitHub plan.
