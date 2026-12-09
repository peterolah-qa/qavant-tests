# qavant-tests
[![Playwright Tests](https://github.com/peterolah-qa/qavant-tests/actions/workflows/playwright.yml/badge.svg)](https://github.com/peterolah-qa/qavant-tests/actions/workflows/playwright.yml)


📊 **[Live test report →](https://peterolah-qa.github.io/qavant-tests/)**

End-to-end, accessibility, i18n and SEO test suite for **[qavant.dev](https://qavant.dev)** —
written with Playwright + TypeScript.

The point of this repo is not to test a brochure site. It is to **treat my own
portfolio like a production fintech application**: continuous, multi-browser,
accessibility-gated, and run against the live site on every push and on a daily
schedule. The tests are the artifact — they show how I think about quality, not
just that I can click through a page.

## What is covered

| Suite | What it proves | Why it matters |
|-------|----------------|----------------|
| `smoke` | The page loads, the skeleton (hero, nav, all 8 sections, canvas) is intact, and there are **no console errors or uncaught exceptions**. | The cheapest, fastest regression net. |
| `i18n` | Language switching (SK/EN/DE) actually swaps copy, the choice **persists via `localStorage`**, **no translated element is ever empty**, no raw key leaks, and **German never causes horizontal overflow**. | The trilingual layer is a real regression surface — a missing key renders blank, and the longest language can break a fixed hero. |
| `contact-form` | The form exposes the contract **Netlify Forms** relies on, the honeypot is present but **off-screen**, and HTML5 validation rejects empty/malformed input. **The form is never actually submitted** — that would pollute the production inbox. | Side-effect-free verification of a no-backend form against a live target. |
| `data-driven` | Contact-form validation driven from a **scenario table** — a 7-case email matrix plus a required-field matrix — so cases live in data, not in logic. | Adding an edge case is a one-line change, and each case reports as its own pass/fail. |
| `api-ui-consistency` | Fetches both CI `status.json` files via the API, validates their schema (`passed ≤ total`, `passRate` matches the ratio), then asserts the live-metrics widget **renders totals that match the API** and drops its DEMO tags. | Catches a class of bug neither a pure-UI nor a pure-API suite sees — e.g. the UI silently falling back to demo data while the API is actually fine. |
| `accessibility` | **axe-core** WCAG 2 A/AA scan in **all three languages**, gated on serious/critical violations, plus single-H1 and `lang` checks. | Accessibility is part of quality, not a checkbox — and translations can introduce their own a11y issues. |
| `seo` | Title, meta description, canonical, Open Graph essentials, three declared locales, and **valid JSON-LD**. | A freelancer's link has to preview well and be found. |
| `responsive` | No horizontal scroll at 360px, hero + contact reachable on mobile. | Most visitors arrive on a phone. |
| `reduced-motion` | With `prefers-reduced-motion`, content is **visible immediately**, not stuck behind an entrance animation. | Motion-sensitive users must still get the content. |
| `visual` *(tagged `@visual`, quarantined)* | Screenshot baselines of the hero and services sections, with the dynamic metrics widget **masked out**. | Visual regression without destabilising the green pipeline — see *Design decisions*. |

## Design decisions

- **Runs against production by default** (`BASE_URL` defaults to `https://qavant.dev`),
  so CI doubles as a synthetic monitor. Point it elsewhere with `BASE_URL=…`.
- **Black-box i18n completeness** — instead of reaching into the page's private
  dictionary, the test renders each language and asserts nothing is blank. It tests
  what the user actually sees.
- **Data-driven over copy-paste** — the email matrix only includes cases all three
  engines agree on, because HTML5 `type=email` is deliberately lenient (`a@b` is
  valid). Knowing where the spec is loose is the difference between asserting
  *behaviour* and asserting *assumptions*.
- **Cross-layer checks** — `api-ui-consistency` exercises the API and the UI in one
  test; agreement between the two layers is itself the assertion.
- **Visual tests are quarantined** — they are tagged `@visual` and excluded from the
  blocking run (`npm test` uses `--grep-invert @visual`). Snapshot baselines are
  environment-specific (OS + browser render text and anti-aliasing differently), so
  they must be generated in the same environment that compares them. Running them in
  the daily pipeline without committed baselines would fail on the first run for the
  wrong reason. Generate with `npm run test:visual:update`, compare with `npm run test:visual`.
- **No destructive actions** — the contact form is validated, never sent. Good test
  hygiene against a live system.
- **Selectors centralised** in `tests/fixtures/constants.ts` — one place to maintain.
- **Cross-browser + mobile** — Chromium, Firefox, WebKit, Pixel 5, iPhone 13.

## Running locally

```bash
npm ci
npx playwright install --with-deps
npm test                    # all projects against https://qavant.dev (excludes @visual)
npm run test:smoke          # just the smoke suite
npm run test:a11y           # just accessibility
npm run report              # open the last HTML report
npm run test:visual         # visual regression (needs committed baselines)
npm run test:visual:update  # generate / refresh visual baselines
```

Switch environment (defaults to prod, so CI stays a synthetic monitor):

```bash
npm test            # = ENV=prod, runs against https://qavant.dev (default)
npm run test:prod   # explicit prod
npm run test:qa     # ENV=qa, runs against a local copy on :8000
BASE_URL=http://localhost:3000 npm test   # one-off override (wins over ENV)
```

### Running the QA target locally

`ENV=qa` points at `http://localhost:8000`, so a local copy of the site has to be
served first. The site is static, so any static server works (no install needed):

```bash
# terminal 1 — serve the site repo on :8000
cd ../qavant            # the website repo
python3 -m http.server 8000

# terminal 2 — run the suite against it
cd ../qavant-tests
npm run test:qa
```

Stop the server with Ctrl+C when done. In a real project `qa` would be a deployed
staging build; locally this stands in for it and proves the env switch works.

## CI

`.github/workflows/playwright.yml` runs the full matrix on every push/PR to `main`,
on a **daily schedule** (synthetic monitoring), and on demand. The HTML report is
uploaded as a build artifact. A red run is a blocked merge — the quality gate. That sentence became true only with
the QA workflow adoption: before it, the test step's `continue-on-error` kept every run green, and `main` had no
required checks. Now the run fails after `status.json` is published, and `scripts/ruleset-main.json` makes the
checks required, with no exceptions. `status.json` therefore lives on its own branch,
[`status`](https://github.com/peterolah-qa/qavant-tests/blob/status/status.json): on a personal account GitHub
Actions cannot be exempted from a ruleset, so the bot that publishes after every run writes there, and the site
reads it from there. `main` has no copy of it. A run that cannot publish, or publishes a stale file, still turns red.

## QA workflow

This suite runs under the [Qavant AI QA workflow](https://github.com/peterolah-qa/qavant-qa-workflow), adopted with its `init.mjs`
(the second repository after [Qavant Pay](https://github.com/peterolah-qa/qavant-pay)). Every PR gets:

- **Guardrails:** 23 lint rules on the tests (no sleeps, no `networkidle`, no missing `await`, no test without an assertion, no
  disabled rule without a reason) and a secret scan of the whole history.
- **QA gate:** a test a PR adds names a requirement ID from [`docs/requirements.md`](docs/requirements.md) and has a qa-trace.
- **Burn-in:** every spec the PR touches runs 5 times against the live site, with no retries.
- **Triage:** when the run fails, masked evidence and a first guess per failing test in the job summary.

The adoption found 7 lint findings. One of them hid a real gap: the accessibility test skipped the language click for Slovak,
the "default" language, but the site picks its language from the browser (en-US in Playwright), so the "SK" audit most likely
checked another language. And the CI had a gate that could not fail: the test step has `continue-on-error` (so that
`status.json` is always published) and nothing turned the run red afterwards, so a PR with failing tests got a green check.
Both are fixed. The first burn-in then found what two CI retries had hidden: the contact-form tests waited for the
whole page (`load`: the 3D hero, fonts, images) and timed out twice in ~260 loads. They now wait for the form they test;
how fast the whole page loads stays the smoke test's job. **Open observation:** the live page's `load` event sometimes
takes over 45 s from GitHub's runners; traces are now kept for the first failure to show which resource holds it up.
Rules for an AI working here: [`AGENTS.md`](AGENTS.md).

## Stack

Playwright Test · TypeScript · @axe-core/playwright · GitHub Actions

---

Built and maintained by **Peter** · [qavant.dev](https://qavant.dev)
