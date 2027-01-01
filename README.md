# S. V. S. Ramakrishna Naidu

![Developer portfolio banner. S. V. S. Ramakrishna Naidu, TypeScript, Flutter and Python.](assets/portfolio-header.svg)

I build web and mobile projects for education, personal finance and civic reporting in India. My current focus is **ZORA**, a full-stack coding and learning platform.

[LinkedIn](https://www.linkedin.com/in/s-v-s-ramakrishna-naidu-39611a444/) · [Featured project](#featured-project--zora) · [Project gallery](#selected-projects) · [Engineering guide](ENGINEERING_GUIDE.md) · [Achievements](#github-achievements)

| Development focus | Explore the work |
| --- | --- |
| Full-stack development | [ZORA](https://github.com/svsramakrishnanaidu-rgb/zora) · Next.js, PostgreSQL, server-side grading |
| AI and language processing | [HYDRO AI](https://github.com/svsramakrishnanaidu-rgb/Hybridai) · Model routing, English/Telugu speech planning |
| Mobile and local persistence | [FinTrack](https://github.com/svsramakrishnanaidu-rgb/fin-tracker) · Flutter, expense storage and recovery |
| Applied software | [DHRUVA AI](https://github.com/svsramakrishnanaidu-rgb/dhruvaai), [LEO.AI](https://github.com/svsramakrishnanaidu-rgb/leo-ai), [LIMITLESS](https://github.com/svsramakrishnanaidu-rgb/limitless), [LEO 2.0](https://github.com/svsramakrishnanaidu-rgb/leo2.0ai) |

## Featured project · [ZORA](https://github.com/svsramakrishnanaidu-rgb/zora)

**Full-stack coding platform · TypeScript · Next.js · PostgreSQL / Supabase**

<a href="https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/docs/redesign-screens/dashboard-desktop.png"><img src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/zora/1c6e928bbbc8f29f7b57e57ce454b8b43ded4426/docs/redesign-screens/dashboard-desktop.png" alt="ZORA dashboard showing the learning and Hunter progression interface" width="100%"></a>

[Open ZORA](https://zora-snowy.vercel.app/learn/TS/1) (sign-in required) · [Architecture](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/docs/architecture/README.md) · [Build checks](https://github.com/svsramakrishnanaidu-rgb/zora/actions) · [Reviewed application commit](https://github.com/svsramakrishnanaidu-rgb/zora/commit/1c6e928bbbc8f29f7b57e57ce454b8b43ded4426)

| Product area | Engineering evidence |
| --- | --- |
| Learning | 1,500 tasks across 15 active tracks and 500 practice labs; server-side assessment with supported language runners |
| Accounts and community | [Session access rules](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/backend/auth/route-access.ts), [site-wide presence test](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/tests/integration/verify-auth-presence.ts) and hunter visibility preferences |
| Progress and fairness | [Concurrent XP claim test](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/tests/integration/verify-xp-idempotency.ts), [moderation rules and reports](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/docs/anti-cheat-moderation.md) |
| Development experience | [Fullscreen learning test](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/tests/integration/verify-learn-fullscreen.ts), [browser runner isolation](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/tests/integration/runner-isolation.mjs) |
| Delivery | [CI/CD and migration design](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/docs/cicd.md); [remaining infrastructure configuration](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/docs/owner-action-checklist.md) |

**What happens when eight requests claim the same reward?** The [concurrency test](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/tests/integration/verify-xp-idempotency.ts) checks that seven requests are marked as duplicates and that the learner's XP matches a single reward.

**Latest application revision checked December 30, 2026** — [`1c6e928`](https://github.com/svsramakrishnanaidu-rgb/zora/commit/1c6e928bbbc8f29f7b57e57ce454b8b43ded4426) passed GitHub build/test, dependency and secret scan, and CodeQL analysis. Vercel reports a successful deployment. Full live feature testing, throughput, and all external service settings are separate from these checks.

## Selected projects

A gallery of six additional applications and research projects, with runnable examples and code links.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/svsramakrishnanaidu-rgb/Hybridai"><img src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/Hybridai/main/docs/artwork/cover.webp" width="100%" alt="Prisms splitting a beam of light"></a>
<h3><a href="https://github.com/svsramakrishnanaidu-rgb/Hybridai">HYDRO AI</a></h3>
<p><sub>Multi-provider AI application</sub></p>
<p><strong>TypeScript · Next.js</strong></p>
<p>Compare AI responses in chat. The speech example turns ₹1,250 into words in Telugu and English.</p>
<p><a href="https://hybraai.vercel.app/">Open app</a> · <a href="https://github.com/svsramakrishnanaidu-rgb/Hybridai/blob/main/examples/spoken-currency.mjs">Speech example</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/svsramakrishnanaidu-rgb/fin-tracker"><img src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/fin-tracker/main/docs/artwork/cover.webp" width="100%" alt="A pencil and coins on an open ledger"></a>
<h3><a href="https://github.com/svsramakrishnanaidu-rgb/fin-tracker">FinTrack</a></h3>
<p><sub>Offline-first mobile application</sub></p>
<p><strong>Dart · Flutter</strong></p>
<p>Log expenses offline and see where the money goes each month. FinTrack stores amounts in whole paise.</p>
<p><a href="https://github.com/svsramakrishnanaidu-rgb/fin-tracker#app-preview">View screens</a> · <a href="https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/examples/paise_total.dart">Currency example</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/svsramakrishnanaidu-rgb/dhruvaai"><img src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/dhruvaai/main/docs/artwork/cover.webp" width="100%" alt="Irrigated fields in Andhra Pradesh"></a>
<h3><a href="https://github.com/svsramakrishnanaidu-rgb/dhruvaai">DHRUVA AI</a></h3>
<p><sub>Agriculture information application</sub></p>
<p><strong>React · TanStack Start</strong></p>
<p>Explore crops in 26 districts of Andhra Pradesh. See why 20 mm of water over one acre comes to 80,937 litres.</p>
<p><a href="https://dhruvaai-eosin.vercel.app/districts">Explore districts</a> · <a href="https://github.com/svsramakrishnanaidu-rgb/dhruvaai/blob/main/examples/water-depth.mjs">Water calculator</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/svsramakrishnanaidu-rgb/leo-ai"><img src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/leo-ai/main/docs/artwork/cover.webp" width="100%" alt="A cyclist on a street after the rain"></a>
<h3><a href="https://github.com/svsramakrishnanaidu-rgb/leo-ai">LEO.AI</a></h3>
<p><sub>Independent civic prototype</sub></p>
<p><strong>React · TypeScript</strong></p>
<p>Try a civic reporting prototype in Telugu, Hindi or English. Choose <strong>Track</strong> and enter <code>LEO-2026-1001</code> to follow a sample pothole report.</p>
<p><a href="https://leo-ai-pi.vercel.app/">Try prototype</a> · <a href="https://github.com/svsramakrishnanaidu-rgb/leo-ai/blob/main/examples/lookup-demo.mjs">Sample report</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/svsramakrishnanaidu-rgb/limitless"><img src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/limitless/main/docs/artwork/cover.webp" width="100%" alt="Pressed basil in a field notebook"></a>
<h3><a href="https://github.com/svsramakrishnanaidu-rgb/limitless">LIMITLESS</a></h3>
<p><sub>Health education application</sub></p>
<p><strong>TypeScript · Next.js</strong></p>
<p>Find plants by regional name in a health education library. Try <code>tulasi</code> in the search example to see related articles and safety notes.</p>
<p><a href="https://limitless-ai-three.vercel.app/library">Browse library</a> · <a href="https://github.com/svsramakrishnanaidu-rgb/limitless/blob/main/examples/library-search.ts">Search example</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/svsramakrishnanaidu-rgb/leo2.0ai"><img src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/leo2.0ai/main/docs/artwork/cover.webp" width="100%" alt="A brass key and glass panels"></a>
<h3><a href="https://github.com/svsramakrishnanaidu-rgb/leo2.0ai">LEO 2.0 AI</a></h3>
<p><sub>Reference policy and research workspace</sub></p>
<p><strong>Python · Reference policy</strong></p>
<p>Test three file permissions. Reading returns <code>AUTO</code>, renaming returns <code>ASK</code> and reading after consent is revoked returns <code>DENY</code>.</p>
<p><a href="https://github.com/svsramakrishnanaidu-rgb/leo2.0ai/blob/main/leo_core/policy.py#L58">Read policy</a> · <a href="https://github.com/svsramakrishnanaidu-rgb/leo2.0ai/blob/main/examples/consent_decisions.py">Example code</a></p>
</td>
</tr>
</table>

## FinTrack in action

The dashboard shows ₹5,520 in total expenses. Switch to the monthly summary to see how three purchases add up to ₹1,804, with shopping accounting for 72%.

<p align="center">
<a href="https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/docs/screenshots/01-dashboard-dark.png"><img src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/fin-tracker/main/docs/screenshots/01-dashboard-dark.png" alt="Dashboard with ₹5,520 in total expenses and ₹1,804 this month" width="24%"></a>
<a href="https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/docs/screenshots/02-add-expense.png"><img src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/fin-tracker/main/docs/screenshots/02-add-expense.png" alt="Expense form with amount, category, date and note" width="24%"></a>
<a href="https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/docs/screenshots/04-summary.png"><img src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/fin-tracker/main/docs/screenshots/04-summary.png" alt="Monthly summary showing shopping as 72% of spending" width="24%"></a>
<a href="https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/docs/screenshots/08-error-state.png"><img src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/fin-tracker/main/docs/screenshots/08-error-state.png" alt="FinTrack offers Retry when saved expenses cannot be read" width="24%"></a>
</p>

**What happens if a save fails?** Say you have ₹100 in expenses and add ₹200. FinTrack writes to storage before updating the dashboard. If that write fails, the total stays at **₹100**. [Save logic](https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/lib/providers/expense_provider.dart#L182-L198) · [Failed save test](https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/test/expense_provider_test.dart#L107-L128)

**What if the journal won’t open?** The last screen shows a read error. You can retry without clearing your records. The test simulates a failed read, restores access and checks that the error disappears. [Retry test](https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/test/expense_provider_test.dart#L130-L143) · [Damaged data test](https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/test/expense_provider_test.dart#L186-L196)

[All FinTrack screens](https://github.com/svsramakrishnanaidu-rgb/fin-tracker#app-preview) · [How HYDRO chooses a second model](https://github.com/svsramakrishnanaidu-rgb/svsramakrishnanaidu-rgb/blob/main/ENGINEERING_GUIDE.md#how-hydro-chooses-a-second-model)

## Project milestones

<details>
<summary>21 engineering milestones across seven projects, with source code and tests</summary>

- **ZORA** keeps private grading examples local when external execution providers are configured. [Private grading checks](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/tests/integration/verify-private-grading.ts)
- **HYDRO AI** passed 227 of 227 speech-planning checks, including recognizing Telugu written in Latin letters and turning ₹1,250 into spoken words. [Speech checks](https://github.com/svsramakrishnanaidu-rgb/Hybridai/blob/498cf773048449f5df8041983376c727f1377cee/scripts/speech-selftest.mjs)
- **DHRUVA AI** maps crops to 26 Andhra Pradesh district entries and includes calculator reference data for 18 crops. [District registry](https://github.com/svsramakrishnanaidu-rgb/dhruvaai/blob/f22e4a53b898741cea3c12eae8262360ab4c6165/src/data/ap-districts.ts) · [Crop reference table](https://github.com/svsramakrishnanaidu-rgb/dhruvaai/blob/f22e4a53b898741cea3c12eae8262360ab4c6165/src/lib/calculators.ts)
- **LIMITLESS** matches questions against plant names and articles. Its tests cover common-name lookups, toxicity notes and what happens when a search finds no match. [Retrieval tests](https://github.com/svsramakrishnanaidu-rgb/limitless/blob/fad4a741bb044e6e47b06d522882416882edf13b/lib/ai/retrieval.test.ts)
- **FinTrack** stores expenses in paise. Tests cover saving and restoring an amount without losing a paise and displaying it with Indian digit grouping, such as ₹12,34,567.89. [Currency tests](https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/test/expense_model_test.dart)
- **LEO.AI** includes English, Telugu and Hindi text for reporting civic issues, including local-language labels for potholes, broken streetlights and water leaks. [Translation dictionaries](https://github.com/svsramakrishnanaidu-rgb/leo-ai/blob/main/src/lib/i18n.ts)
- **LEO 2.0** includes tests for its reference permission policy. They cover expired consent, revoked consent and requests to act on a different file from the one the user approved. [Consent tests](https://github.com/svsramakrishnanaidu-rgb/leo2.0ai/blob/main/tests/test_policy.py)

| Project | Implementation milestone | Behavior you can verify |
| --- | --- | --- |
| ZORA | [Concurrent reward claims](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/tests/integration/verify-xp-idempotency.ts) | Eight requests for one quest produce a single reward record. |
| ZORA | [JavaScript isolation](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/tests/integration/runner-isolation.mjs) | The browser test checks that learner code runs without access to the page’s window or document. |
| HYDRO AI | [Adaptive model ranking](https://github.com/svsramakrishnanaidu-rgb/Hybridai/blob/main/src/core/router.ts) | After three recorded calls, the router estimates a model’s reliability from its successes and failures. |
| HYDRO AI | [Contradiction tracking](https://github.com/svsramakrishnanaidu-rgb/Hybridai/blob/main/src/core/claims.ts) | When two similar claims have opposite polarity, the claim ledger keeps them separate and records the conflict. |
| DHRUVA AI | [District crop lists](https://github.com/svsramakrishnanaidu-rgb/dhruvaai/blob/main/src/data/ap-districts.ts) | The district lookup preserves the curated crop order and appends additional matches once per crop slug. |
| DHRUVA AI | [Water-depth conversion](https://github.com/svsramakrishnanaidu-rgb/dhruvaai/blob/main/examples/water-depth.mjs) | A worked example converts a depth of 20 mm across one acre into 80,937 litres. |
| FinTrack | [Recovery from a failed save](https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/test/expense_provider_test.dart) | A simulated storage failure leaves the previous expense list intact. |
| FinTrack | [Partial record recovery](https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/test/expense_provider_test.dart) | The loader skips a damaged record and restores valid expenses alongside it. |
| LEO.AI | [Offline report classification](https://github.com/svsramakrishnanaidu-rgb/leo-ai/blob/main/src/lib/ai.ts) | When provider classification is unavailable, keyword scores select the report category. |
| LEO.AI | [Tracking by ID](https://github.com/svsramakrishnanaidu-rgb/leo-ai/blob/main/examples/lookup-demo.mjs) | The demo finds a pothole report and prints the four stages in its sample timeline. |
| LIMITLESS | [Partial wellness logs](https://github.com/svsramakrishnanaidu-rgb/limitless/blob/main/lib/health.test.ts) | The summary scores only the measures the user logged and signals when no data is available. |
| LIMITLESS | [Language fallback](https://github.com/svsramakrishnanaidu-rgb/limitless/blob/main/lib/health.test.ts) | An unknown language code resolves to English, and missing translations have a tested fallback. |
| LEO 2.0 AI | [Approval for external writes](https://github.com/svsramakrishnanaidu-rgb/leo2.0ai/blob/main/examples/consent_decisions.py) | The same scoped file grant permits a read and asks for fresh approval before a rename. |
| LEO 2.0 AI | [Unknown action handling](https://github.com/svsramakrishnanaidu-rgb/leo2.0ai/blob/main/tests/test_policy.py) | The reference policy returns `DENY` when it cannot recognize an action’s impact. |

</details>

<details>
<summary>Portfolio artwork</summary>

![An Andhra street, rice fields and a developer’s desk at sunset](assets/portfolio-cover.webp)

</details>

## GitHub achievements

**3 of 6 free achievement types earned · 4 of 18 milestones verified** as of January 1, 2027. GitHub shows Quickdraw, YOLO and Pull Shark (Bronze · x2). [Official achievement history](https://github.com/svsramakrishnanaidu-rgb?tab=achievements)

<details>
<summary>View all 18 milestones and community-reported thresholds</summary>

| Achievement | Profile status | Activity | Base | Bronze | Silver | Gold |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Quickdraw | Earned | Close an issue or pull request within five minutes of opening it | 1 | — | — | — |
| YOLO | Earned | Merge a pull request without a review | 1 | — | — | — |
| Pull Shark | Earned · Bronze (x2) | Author pull requests that are merged | 2 | 16 | 128 | 1,024 |
| Pair Extraordinaire | Upcoming | Co-author commits in merged pull requests | 1 | 10 | 24 | 48 |
| Galaxy Brain | Upcoming | Receive accepted answers in eligible GitHub Discussions | 2 | 8 | 16 | 32 |
| Starstruck | Upcoming | Receive stars on a single repository | 16 | 128 | 512 | 4,096 |

GitHub awards achievements automatically. The thresholds above come from community observations. [GitHub’s profile documentation](https://docs.github.com/en/account-and-profile/reference/profile-reference#earning-achievements) · [Community tier reference](https://github.com/Schweinepriester/github-profile-achievements) · [My public merged pull requests](https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3Asvsramakrishnanaidu-rgb&type=pullrequests)

</details>

<details>
<summary>Other known achievements and their availability</summary>

| Availability | Achievements |
| --- | --- |
| Public sponsorship | Public Sponsor |
| Associated with improvements to GitHub’s own interface. Public eligibility is unclear. | Finishing Touch |
| Disabled, according to community records | Heart On Your Sleeve, Open Sourcerer |
| Past events | Arctic Code Vault Contributor, Mars 2020 Contributor |
| Internal GitHub programs, according to community records | Proxima Pioneer, Proxima Staffshipper, Proxima Staffuser |

[Community achievement catalog](https://github.com/Schweinepriester/github-profile-achievements)

</details>
