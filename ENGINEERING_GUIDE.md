# Engineering notes

[Portfolio](README.md) · [Browser demos](#browser-demos) · [Local examples](#run-the-project-examples) · [Design decisions](#inside-the-seven-projects) · [Test results](#reproduce-the-recorded-results)

## Browser demos

- **ZORA** — Sign in to [open the first TypeScript task](https://zora-snowy.vercel.app/learn/TS/1) and compare the sample input with the expected output. [Browse the source](https://github.com/svsramakrishnanaidu-rgb/zora)

- **DHRUVA AI** — Pick a district and follow a crop from the local list to its reference page. [Open District Explorer](https://dhruvaai-eosin.vercel.app/districts)
- **LEO.AI** — From the home page, choose **Track** and enter `LEO-2026-1001`. The four stages belong to a sample pothole report. [Open the civic reporting prototype](https://leo-ai-pi.vercel.app/)
- **LIMITLESS** — Explore the health education catalog. The local example below shows how the assistant searches the underlying records. [Browse the library](https://limitless-ai-three.vercel.app/library)
- **HYDRO AI** — Explore the chat interface. Live responses depend on the configured providers. The bilingual example runs locally without a key. [Open HYDRO](https://hybraai.vercel.app/)

## Run the project examples

Each heading links to the source repository. The HYDRO example includes the clone step. For the other projects, run the commands from the root of a local checkout. All seven examples use local data and require no AI credentials.

### [ZORA](https://github.com/svsramakrishnanaidu-rgb/zora)

With Bun and the project dependencies installed, run this from the ZORA repository root. The test uses a temporary PGlite database.

```sh
bun tests/integration/verify-xp-idempotency.ts
```

Look for a single reward after eight simultaneous claims. [Read the assertions](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/tests/integration/verify-xp-idempotency.ts).

### [HYDRO AI](https://github.com/svsramakrishnanaidu-rgb/Hybridai)

With Node.js 24, run the same amount through two language rules.

```sh
git clone --depth 1 https://github.com/svsramakrishnanaidu-rgb/Hybridai.git
cd Hybridai
node examples/spoken-currency.mjs
```

The English sentence expands ₹1,250 to “one thousand two hundred fifty rupees.” The Telugu sentence ends with “రూపాయలు.” The program prints the text a speech engine would receive. [Speech example](https://github.com/svsramakrishnanaidu-rgb/Hybridai/blob/main/examples/spoken-currency.mjs)

### [FinTrack](https://github.com/svsramakrishnanaidu-rgb/fin-tracker)

Use Flutter with Dart `^3.13.7`. The first command resolves the package import used by the example.

```sh
flutter pub get
dart examples/paise_total.dart 125.50 49.25
```

The output is `17475 paise = ₹174.75`. Try `123456.99 0.01` to see how a carry across the decimal point produces ₹1,23,457.00. [Currency example](https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/examples/paise_total.dart)

### [DHRUVA AI](https://github.com/svsramakrishnanaidu-rgb/dhruvaai)

```sh
node examples/water-depth.mjs
```

With Node.js 24, the sample calculates `1 × 4 mm/day × 5 days = 20 mm`. An acre covers 4,046.86 m². Multiplying the depth by that area gives 80,937.2 litres, which rounds to **80,937 litres**. [Water-depth example](https://github.com/svsramakrishnanaidu-rgb/dhruvaai/blob/main/examples/water-depth.mjs)

### [LEO.AI](https://github.com/svsramakrishnanaidu-rgb/leo-ai)

```sh
node examples/lookup-demo.mjs LEO-2026-1001
```

With Node.js 24, the lookup prints `pothole (high)` followed by the stages `submitted`, `department_identified`, `under_review` and `work_started`. An unknown ID exits with status 1. [Tracking example](https://github.com/svsramakrishnanaidu-rgb/leo-ai/blob/main/examples/lookup-demo.mjs)

### [LIMITLESS](https://github.com/svsramakrishnanaidu-rgb/limitless)

Use Node.js 22 with npm. The first command installs the locked dependencies.

```sh
npm ci
npx --no-install vite-node examples/library-search.ts tulasi
npx --no-install vite-node examples/library-search.ts zzzz qqqq
```

Compare the plant and article matches for Tulasi with the explicit no-match message for the second query. [Library example](https://github.com/svsramakrishnanaidu-rgb/limitless/blob/main/examples/library-search.ts)

### [LEO 2.0 AI](https://github.com/svsramakrishnanaidu-rgb/leo2.0ai)

```sh
python3 -m examples.consent_decisions
```

With Python 3.11 or later, the policy returns `AUTO` for the read, `ASK` for the rename and `DENY` for the read after revocation. All three requests use a simulated file and a fixed clock. [Permission example](https://github.com/svsramakrishnanaidu-rgb/leo2.0ai/blob/main/examples/consent_decisions.py)

## Inside the seven projects

### How ZORA prevents duplicate rewards

A learner may retry a claim while the first request is still in flight. The [reward service](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/backend/rpg/server.ts) handles the claim. The [integration test](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/tests/integration/verify-xp-idempotency.ts) sends eight concurrent requests for the same quest, counts the reward rows and checks the profile total. It also checks that different rewards still add up correctly.

### How ZORA handles account presence

The [route access allowlist](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/backend/auth/route-access.ts) keeps authentication pages public. Protected pages require a verified session. Each authenticated tab has a connection identifier scoped to its session. The [shared presence migration](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/database/migrations/0011_world_hunters_presence.sql) stores heartbeat expiry and visibility state so the directory can reconcile presence across server instances. The [browser integration test](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/tests/integration/verify-auth-presence.ts) covers signed-out requests, forged cookies, page navigation, multiple tabs and disconnects. Run it against a disposable local database using the instructions in the test file.

### How ZORA moderates accounts

The [moderation design](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/docs/anti-cheat-moderation.md) separates community reports from server-observed risk signals. It documents warnings, suspensions, appeals, administrator controls and the test coverage. Production configuration and operational limits remain in the [owner checklist](https://github.com/svsramakrishnanaidu-rgb/zora/blob/main/docs/owner-action-checklist.md).

### How HYDRO chooses a second model

The router filters out offline providers and ranks the remaining candidates. After it selects the first model, it adds **0.06** for a provider absent from the team and **0.03** for a primary strength absent from the team. These bonuses apply when selecting additional models. [Ranking and team selection](https://github.com/svsramakrishnanaidu-rgb/Hybridai/blob/main/src/core/router.ts#L57-L107)

Consider two illustrative candidates for the second slot.

| Candidate | Calculation | Score |
| --- | --- | ---: |
| A | 0.84 + 0 + 0 | 0.84 |
| B | 0.80 + 0.06 + 0.03 | **0.89** |

B wins the second slot. If the first model already covered B’s provider, B would score 0.83 and A would win.

```mermaid
flowchart TD
    R["Rank online models"] --> A{"Any available?"}
    A -->|No| E["Return empty team"]
    A -->|Yes| S["Select highest score"]
    S --> N{"Team full or pool exhausted?"}
    N -->|Yes| O["Return team"]
    N -->|No| B["Score remaining models with bonuses"]
    B --> P["Add best candidate"]
    P --> N
```

### How FinTrack handles a failed save

<p align="center">
<a href="https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/docs/screenshots/01-dashboard-dark.png"><img src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/fin-tracker/main/docs/screenshots/01-dashboard-dark.png" alt="Dark dashboard with expense totals" width="29%"></a>
<a href="https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/docs/screenshots/02-add-expense.png"><img src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/fin-tracker/main/docs/screenshots/02-add-expense.png" alt="New expense form" width="29%"></a>
<a href="https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/docs/screenshots/04-summary.png"><img src="https://raw.githubusercontent.com/svsramakrishnanaidu-rgb/fin-tracker/main/docs/screenshots/04-summary.png" alt="Monthly spending summary" width="29%"></a>
</p>

The app parses rupee amounts into integer paise. It writes the proposed records to storage before publishing the new list. The failure test starts with 10,000 paise and simulates a failed attempt to add another 20,000. Both storage and the dashboard retain a single entry worth ₹100. [Parser](https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/lib/utils/formatters.dart#L138) · [Save operation](https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/lib/providers/expense_provider.dart#L182-L198) · [Regression test](https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/test/expense_provider_test.dart#L107-L128)

### How DHRUVA combines two crop lists

A crop can appear in both a district’s curated list and the broader crop index. The lookup emits the curated records first and tracks the crop identifiers it has seen. It then appends only new matches, preserving the order of the district selections. [District lookup](https://github.com/svsramakrishnanaidu-rgb/dhruvaai/blob/main/src/data/ap-districts.ts#L92-L106)

### How LEO.AI finds a report

The tracking page trims the ID and converts it to uppercase. It searches the browser’s saved reports first, then the bundled samples. A new report stays in the browser where it was created. The demo ID works in a fresh browser because it ships with the prototype. [Lookup logic](https://github.com/svsramakrishnanaidu-rgb/leo-ai/blob/main/src/pages/TrackPage.tsx#L18-L33) · [Sample records](https://github.com/svsramakrishnanaidu-rgb/leo-ai/blob/main/src/lib/storage.ts#L52)

### How LIMITLESS limits search results

The ranker considers up to 24 distinct terms. A match in a plant’s common name scores six points, a scientific name five and a regional name three. The assistant receives up to three articles and two plants. An empty query returns an empty string, while an unmatched search produces an explicit message. [Ranker](https://github.com/svsramakrishnanaidu-rgb/limitless/blob/main/lib/ai/retrieval.ts#L17-L80) · [Search tests](https://github.com/svsramakrishnanaidu-rgb/limitless/blob/main/lib/ai/retrieval.test.ts#L18-L42)

### How LEO 2.0 checks consent

The Python reference policy checks the actor, owner, file, requested capability and expiry. A valid grant can authorize a read automatically. A rename still requires approval, and revoking the grant blocks both operations. The calling application handles execution. [Policy](https://github.com/svsramakrishnanaidu-rgb/leo2.0ai/blob/main/leo_core/policy.py#L58) · [Decision tests](https://github.com/svsramakrishnanaidu-rgb/leo2.0ai/blob/main/tests/test_policy.py)

### Reproduce the recorded results

The following results are tied to the linked revisions. Run each command from the corresponding repository root.

| Project revision | Runtime and command | Recorded result |
| --- | --- | --- |
| [Hybridai at 498cf77](https://github.com/svsramakrishnanaidu-rgb/Hybridai/commit/498cf773048449f5df8041983376c727f1377cee) | Node.js 24.22.3 · `node scripts/speech-selftest.mjs` | 227 of 227 speech-planning assertions passed. These checks cover text preparation and routing. |
| [leo2.0ai at 24e14d0](https://github.com/svsramakrishnanaidu-rgb/leo2.0ai/commit/24e14d0e31b8a4a73a055f911d1510e48d5b565a) | Python 3.12.16 · `python3 -m unittest discover -s tests -p test_policy.py` | 11 of 11 reference policy tests passed. This suite exercises the Python decision logic. |
