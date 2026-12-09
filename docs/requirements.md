# Requirements · Qavant tests

What the live site qavant.dev must do, by area. Every test a PR **adds** names the ID it proves in its title,
e.g. `… (I18N-03)`, and the QA gate checks that the ID is defined here and has a qa-trace. Existing tests are
not judged; `qa-gate.mjs --debt` reports how many carry an ID.

| Prefix | Area | Spec |
| --- | --- | --- |
| SMK | the site loads without JS errors or same-origin failures | `smoke.spec.ts` |
| A11Y | no serious or critical WCAG 2 A/AA violation, in every language | `accessibility.spec.ts` |
| I18N | four languages, no empty text, no raw keys | `i18n.spec.ts` |
| SEO | title, description, canonical, structured data | `seo.spec.ts` |
| FORM | the contact form validates and never sends from a test | `contact-form.spec.ts`, `data-driven.spec.ts` |
| RESP | usable from phone to desktop | `responsive.spec.ts` |
| VIS | visual baselines (on demand) | `visual.spec.ts` |
| API | what the page shows matches its data source | `api-ui-consistency.spec.ts` |
| DATA | data-driven variants of the above | `data-driven.spec.ts` |

| ID | Requirement | Status |
| --- | --- | --- |
