![Illustrated Andhra landscape from a street and cultivated fields to a developer’s desk](assets/portfolio-cover.webp)

# S. V. S. Ramakrishna Naidu

I build AI applications and software for the web and mobile. My projects explore questions I can test in code: how an assistant decides which model to call, how a mobile app preserves every paise, and when a tool needs fresh permission to act.

[Selected projects](#selected-projects) · [Engineering guide](ENGINEERING_GUIDE.md#inside-the-six-projects) · [GitHub achievements](#github-achievements) · [LinkedIn](https://www.linkedin.com/in/s-v-s-ramakrishna-naidu-39611a444/)

## Selected projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/svsramakrishnanaidu-rgb/Hybridai"><img width="100%" alt="Prisms on an optics bench" src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/Hybridai/main/docs/artwork/cover.webp"/></a>
<h3><a href="https://github.com/svsramakrishnanaidu-rgb/Hybridai">HYDRO AI</a></h3>
<p><strong>Multi-provider AI</strong><br/>Follow a question from routing to streamed synthesis, or run the English–Telugu speech normalizer.</p>
<p><a href="https://github.com/svsramakrishnanaidu-rgb/Hybridai/blob/main/examples/spoken-currency.mjs">Example program</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/svsramakrishnanaidu-rgb/fin-tracker"><img width="100%" alt="A pocket ledger and coins" src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/fin-tracker/main/docs/artwork/cover.webp"/></a>
<h3><a href="https://github.com/svsramakrishnanaidu-rgb/fin-tracker">FinTrack</a></h3>
<p><strong>Flutter and Dart</strong><br/>Trace a rupee amount from text input to integer paise, local storage and the monthly summary.</p>
<p><a href="https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/examples/paise_total.dart">Example program</a> · <a href="https://github.com/svsramakrishnanaidu-rgb/fin-tracker#app-preview">App screenshots</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/svsramakrishnanaidu-rgb/dhruvaai"><img width="100%" alt="Irrigated rice fields and palms" src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/dhruvaai/main/docs/artwork/cover.webp"/></a>
<h3><a href="https://github.com/svsramakrishnanaidu-rgb/dhruvaai">DHRUVA AI</a></h3>
<p><strong>Agricultural software</strong><br/>Explore the Andhra Pradesh district-to-crop lookup and run a water-depth calculation.</p>
<p><a href="https://github.com/svsramakrishnanaidu-rgb/dhruvaai/blob/main/examples/water-depth.mjs">Example program</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/svsramakrishnanaidu-rgb/leo-ai"><img width="100%" alt="A cyclist on an Andhra street" src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/leo-ai/main/docs/artwork/cover.webp"/></a>
<h3><a href="https://github.com/svsramakrishnanaidu-rgb/leo-ai">LEO.AI</a></h3>
<p><strong>Civic reporting prototype</strong><br/>Follow a sample street report through classification, local storage and tracking.</p>
<p><a href="https://github.com/svsramakrishnanaidu-rgb/leo-ai/blob/main/examples/lookup-demo.mjs">Example program</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/svsramakrishnanaidu-rgb/limitless"><img width="100%" alt="A botanical notebook and pressed basil" src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/limitless/main/docs/artwork/cover.webp"/></a>
<h3><a href="https://github.com/svsramakrishnanaidu-rgb/limitless">LIMITLESS</a></h3>
<p><strong>Health education</strong><br/>Inspect how a reader’s question retrieves matching articles and plant records.</p>
<p><a href="https://github.com/svsramakrishnanaidu-rgb/limitless/blob/main/examples/library-search.ts">Example program</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/svsramakrishnanaidu-rgb/leo2.0ai"><img width="100%" alt="A key and stacked glass apertures" src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/leo2.0ai/main/docs/artwork/cover.webp"/></a>
<h3><a href="https://github.com/svsramakrishnanaidu-rgb/leo2.0ai">LEO 2.0 AI</a></h3>
<p><strong>Python reference policy</strong><br/>Run the same file grant through a read, an external write and a revoked-consent check.</p>
<p><a href="https://github.com/svsramakrishnanaidu-rgb/leo2.0ai/blob/main/examples/consent_decisions.py">Example program</a></p>
</td>
</tr>
</table>

## Engineering spotlight

**How does HYDRO choose a second model?** It first ranks online candidates using accuracy, domain fit, reliability, speed and price. When a request calls for several drafts, the next candidate can earn a selection bonus for bringing a different provider or primary strength. The effect is visible in the team-selection code. [Router implementation](https://github.com/svsramakrishnanaidu-rgb/Hybridai/blob/main/src/core/router.ts)

~~~mermaid
flowchart TD
    R["Rank available models"] --> A["Select first model"]
    A --> N{"Another expert needed?"}
    N -->|No| O["Return selected team"]
    N -->|Yes| C{"Unused candidate available?"}
    C -->|No| O
    C -->|Yes| B["Apply diversity bonuses and select"]
    B --> N
~~~

## Project milestones

These 18 engineering milestones link to implementations and tests across my six projects.

- **HYDRO AI** passed 227 of 227 speech-planning checks, including recognizing Telugu written in Latin letters and turning ₹1,250 into spoken words. [Speech checks](https://github.com/svsramakrishnanaidu-rgb/Hybridai/blob/498cf773048449f5df8041983376c727f1377cee/scripts/speech-selftest.mjs)
- **DHRUVA AI** maps crops to 26 Andhra Pradesh district entries and includes calculator reference data for 18 crops. [District registry](https://github.com/svsramakrishnanaidu-rgb/dhruvaai/blob/f22e4a53b898741cea3c12eae8262360ab4c6165/src/data/ap-districts.ts) · [Crop reference table](https://github.com/svsramakrishnanaidu-rgb/dhruvaai/blob/f22e4a53b898741cea3c12eae8262360ab4c6165/src/lib/calculators.ts)
- **LIMITLESS** matches questions against plant names and articles. Its tests cover common-name lookups, toxicity notes and what happens when a search finds no match. [Retrieval tests](https://github.com/svsramakrishnanaidu-rgb/limitless/blob/fad4a741bb044e6e47b06d522882416882edf13b/lib/ai/retrieval.test.ts)
- **FinTrack** stores expenses in paise. Tests cover saving and restoring an amount without losing a paise and displaying it with Indian digit grouping, such as ₹12,34,567.89. [Currency tests](https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/test/expense_model_test.dart)
- **LEO.AI** includes English, Telugu and Hindi text for reporting civic issues, including local-language labels for potholes, broken streetlights and water leaks. [Translation dictionaries](https://github.com/svsramakrishnanaidu-rgb/leo-ai/blob/main/src/lib/i18n.ts)
- **LEO 2.0** includes tests for its reference permission policy. They cover expired consent, revoked consent and requests to act on a different file from the one the user approved. [Consent tests](https://github.com/svsramakrishnanaidu-rgb/leo2.0ai/blob/main/tests/test_policy.py)

<details>
<summary>Explore 12 more engineering milestones</summary>

| Project | Implementation milestone | Behavior you can verify |
| --- | --- | --- |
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

## GitHub achievements

**3 of 6 free achievement types earned** as of December 11, 2026. These six have 18 milestones when each base award and tier upgrade is counted once. [Official achievement history](https://github.com/svsramakrishnanaidu-rgb?tab=achievements)

<details>
<summary>Earned badges, next targets and tier thresholds</summary>

| Achievement | Profile status | Activity | Base | Bronze | Silver | Gold |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Quickdraw | Earned | Close an issue or pull request within five minutes of opening it | 1 | — | — | — |
| YOLO | Earned | Merge a pull request without a review | 1 | — | — | — |
| Pull Shark | Earned · base | Author pull requests that are merged | 2 | 16 | 128 | 1,024 |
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

## Technologies

TypeScript, React and Next.js for web applications, Flutter and Dart for mobile interfaces, and Python for policy experiments. Project checks and recorded results are linked in the [engineering guide](ENGINEERING_GUIDE.md#inside-the-six-projects).
