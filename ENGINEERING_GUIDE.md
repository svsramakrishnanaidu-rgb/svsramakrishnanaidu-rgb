# Developer portfolio — Architecture and project review index

This companion to the [profile README](README.md) provides a technical reading route through the six project repositories. It distinguishes software applications, independent prototypes and research specifications. It is not a claim that every feature is live or that all projects share a backend.

## Portfolio relationship map

~~~mermaid
flowchart TD
 P[Developer portfolio]
 P --> H[HYDRO AI - orchestration application]
 P --> D[DHRUVA AI - agriculture]
 P --> L[LEO.AI - civic prototype]
 P --> W[LIMITLESS - wellness education]
 P --> F[FinTrack - expense journal]
 P --> A[LEO 2.0 - agent specification]
~~~

## Technical reading paths

| Repository | Suggested reviewer focus |
| --- | --- |
| [Hybridai](https://github.com/svsramakrishnanaidu-rgb/Hybridai) | Model routing, claim evaluation, voice/vision and provider boundaries |
| [dhruvaai](https://github.com/svsramakrishnanaidu-rgb/dhruvaai) | React/TanStack route organization and agricultural data quality |
| [leo-ai](https://github.com/svsramakrishnanaidu-rgb/leo-ai) | Browser-local report lifecycle and client/server security boundary |
| [limitless](https://github.com/svsramakrishnanaidu-rgb/limitless) | Health education, server-side provider failover and privacy |
| [fin-tracker](https://github.com/svsramakrishnanaidu-rgb/fin-tracker) | Flutter UI, local expense storage and integer arithmetic |
| [leo2.0ai](https://github.com/svsramakrishnanaidu-rgb/leo2.0ai) | Planned agent architecture and reference permission policy |

## Inside the six projects

| Project | What to inspect | Example |
| --- | --- | --- |
| HYDRO AI | [Speech planning checks](https://github.com/svsramakrishnanaidu-rgb/Hybridai/blob/498cf773048449f5df8041983376c727f1377cee/scripts/speech-selftest.mjs) | One check converts ₹1,250 into English words. Another checks that the planner uses the Telugu word for rupees in a Telugu sentence. |
| DHRUVA AI | [District registry](https://github.com/svsramakrishnanaidu-rgb/dhruvaai/blob/f22e4a53b898741cea3c12eae8262360ab4c6165/src/data/ap-districts.ts) and [crop calculators](https://github.com/svsramakrishnanaidu-rgb/dhruvaai/blob/f22e4a53b898741cea3c12eae8262360ab4c6165/src/lib/calculators.ts) | The registry connects 26 district entries to local crop lists. The calculator table contains 18 crop entries with seed rates, growing durations and water requirements. |
| LIMITLESS | [Search implementation](https://github.com/svsramakrishnanaidu-rgb/limitless/blob/fad4a741bb044e6e47b06d522882416882edf13b/lib/ai/retrieval.ts) and [retrieval tests](https://github.com/svsramakrishnanaidu-rgb/limitless/blob/fad4a741bb044e6e47b06d522882416882edf13b/lib/ai/retrieval.test.ts) | A search can return up to three articles and two plant entries. Tests cover common-name matches and the message returned when no entry matches. |
| LEO.AI | [Complaint storage](https://github.com/svsramakrishnanaidu-rgb/leo-ai/blob/6fe1646e495c25c16d2fab080617290679b2854d/src/lib/storage.ts) | The prototype saves a report in the browser, finds it by tracking ID and adds a dated entry when its status changes. |
| FinTrack | [Expense storage tests](https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/3cb40aead28f20d93bdf9d4c5e5ac6d6052de5a0/test/expense_provider_test.dart) | Tests follow an expense through creation, editing and deletion. They also cover recovering from a failed storage read. |
| LEO 2.0 AI | [Consent policy](https://github.com/svsramakrishnanaidu-rgb/leo2.0ai/blob/24e14d0e31b8a4a73a055f911d1510e48d5b565a/leo_core/policy.py) and [policy tests](https://github.com/svsramakrishnanaidu-rgb/leo2.0ai/blob/24e14d0e31b8a4a73a055f911d1510e48d5b565a/tests/test_policy.py) | The reference policy checks who granted access, which file it covers and whether the grant is still valid. An external write requires fresh approval. |

### Reproduce the recorded results

From the root of a checkout at the linked revision, run the corresponding command.

| Project revision | Runtime and command | Recorded result |
| --- | --- | --- |
| [Hybridai at 498cf77](https://github.com/svsramakrishnanaidu-rgb/Hybridai/commit/498cf773048449f5df8041983376c727f1377cee) | Node.js 24.22.3 · `node scripts/speech-selftest.mjs` | 227 of 227 speech-planning assertions passed. Playback quality and live provider availability require separate checks. |
| [leo2.0ai at 24e14d0](https://github.com/svsramakrishnanaidu-rgb/leo2.0ai/commit/24e14d0e31b8a4a73a055f911d1510e48d5b565a) | Python 3.12.16 · `python3 -m unittest discover -s tests -p test_policy.py` | 11 of 11 reference policy tests passed. This suite exercises the Python decision logic. |

## Run the project examples

Run each command from its own repository root. The examples use bundled data or local functions and require no model credentials.

| Project | Command | What to look for |
| --- | --- | --- |
| [HYDRO AI](https://github.com/svsramakrishnanaidu-rgb/Hybridai/blob/main/examples/spoken-currency.mjs) | `node examples/spoken-currency.mjs` | The same rupee amount becomes spoken text in English and Telugu. |
| [FinTrack](https://github.com/svsramakrishnanaidu-rgb/fin-tracker/blob/main/examples/paise_total.dart) | `dart examples/paise_total.dart 125.50 49.25` | The sum is 17,475 paise, formatted as ₹174.75. |
| [DHRUVA AI](https://github.com/svsramakrishnanaidu-rgb/dhruvaai/blob/main/examples/water-depth.mjs) | `node examples/water-depth.mjs` | A 20 mm water depth over one acre corresponds to 80,937 litres after rounding. |
| [LEO.AI](https://github.com/svsramakrishnanaidu-rgb/leo-ai/blob/main/examples/lookup-demo.mjs) | `node examples/lookup-demo.mjs LEO-2026-1001` | A seeded pothole report has a four-event sample timeline. |
| [LIMITLESS](https://github.com/svsramakrishnanaidu-rgb/limitless/blob/main/examples/library-search.ts) | `npx --no-install vite-node examples/library-search.ts tulasi` | A lexical search returns library and plant records for holy basil. Run `npm ci` first. |
| [LEO 2.0](https://github.com/svsramakrishnanaidu-rgb/leo2.0ai/blob/main/examples/consent_decisions.py) | `python3 -m examples.consent_decisions` | A scoped read returns AUTO, an external write returns ASK and a revoked grant returns DENY. |

Use Node.js 24 for the direct TypeScript imports, a compatible Dart 3 SDK for the FinTrack example, and Python 3.11 or newer for the reference policy.

## Shared engineering principles

~~~mermaid
flowchart LR
 A[Problem] --> B[Scope and requirements]
 B --> C[Architecture and trust boundaries]
 C --> D[Implementation]
 D --> E[Tests and measured evidence]
 E --> F[Documentation]
 F --> G[Review and iteration]
~~~

Projects should be evaluated according to their actual scope. A local prototype can demonstrate useful design without providing production infrastructure. A specification can demonstrate architectural thinking without constituting a shipped application. A successful build proves compilation for a particular environment, not real-world accuracy or security.

For AI projects, explain which component calls models, how failure is represented, where credentials are stored and what data leaves the device. For domain applications, identify which information is educational and which requires professional validation. For mobile and web projects, show real interface screenshots tied to a reproducible version. Use source links instead of unsupported user counts, performance claims or professional credentials.

## Proposed portfolio maintenance

Review project status whenever functionality changes. Keep a short profile README and place deeper technical explanations in individual repositories. Track broken links, dependency risks, CI status and unresolved security concerns. Add new case studies only when their scope and attribution are clear. Retain user work and avoid synthetic contributions or unnecessary commits.
