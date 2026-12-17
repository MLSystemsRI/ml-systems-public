# ML Systems — the Deconstruction-to-Construction Equity Loop

> **Tougher Problems Inspire Creative Solutions.**
>
> ML Systems is a Rhode Island construction company (NAICS 236115) building the
> software layer for a circular building economy: homeowners reach capital markets,
> houses are **deconstructed** instead of demolished, and the recovered materials
> go through **Reuse, Resale, Recycle** — a circular loop that compounds equity, cycle after cycle,
> and leaves the home larger each time.

This repository is the **public reference** for the ML Systems platform: the mobile
app's UI layer plus the conceptual documentation for the ideas that make the system
distinctive — the **Value Chain**, the **Master Ledger**, the **Collective Ontology**,
**Ontological Compression**, and the **Seven Minds**. These concepts are not
documented on any of the marketing sites (`mlsystemsri.com`, `.net`, `.info`,
`.store`, `.xyz`); this repo is where they live in the open.

The proprietary engine — backend API, data layer, and the ontology/ledger/compression
algorithms — is intentionally **not** included here. See [What's public vs private](#whats-public-vs-private).

---

## 📱 Get the app

| Platform | Status | Link |
|---|---|---|
| **iOS** (App Store) | ✅ Approved & live | https://apps.apple.com/app/id6799697171 |
| **Android** (Google Play) | ✅ Approved & live | https://play.google.com/store/apps/details?id=com.mlsystems.app |
| **Web (guest preview)** | 🌐 Live | https://try.mlsystemsri.com |

App bundle id: `com.mlsystems.app` · Built with Expo / React Native.

---

## The one-paragraph version

Most homes in Rhode Island's housing stock sit on ~1960s foundations that are the real
limiting factor. ML Systems starts a homeowner at **Loan Origination** (a reverse-auction
"Loan Pit" where lenders compete to fund them), **deconstructs** the existing structure to
recover 80–90% of its materials, and **rebuilds** the home from those recovered materials (+10% footprint,
+1 story per cycle). The materials stay in the loop; the rebuild creates real, physical equity —
not market appreciation — and the homeowner can *choose* to keep building. That choice is the flywheel.
Every house that moves through the loop becomes ground-truth data: a fully specified
construction sequence that is, itself, the most valuable product ML Systems makes.

## Why it exists

The company was formed on December 3, 2025, after the founder's own crisis about the **pace** of
AI — capability compounding exponentially, human understanding growing linearly, and the gap
landing first on ordinary people's houses, equity and lenders. He could not slow the frontier; he
could build the slow lane in one industry, on purpose. That is why the agents **claim** but may
never **ground**, why only a human stamps, and why the first thing a machine learning system does
to a house here is keep it out of the landfill. When Dario Amodei wrote *We Must Pace the
Frontier* on September 12, 2026 — with Sam Altman and Elon Musk agreeing the same day — the
founder answered from the ground. → [`why/`](why/) · [the piece](why/articles/pace-the-frontier-pace-the-house.md)

## The value chain

```
Loan Origination  →  Deconstruction  →  Construction  ──┐
   (Loan Pit)         (80–90% recovery)   (+10% SF, +1 story)
        ▲                                                 │
        └──────────── equity loop ────────────────────────┘
              the homeowner chooses to keep building
```

Read the deep dives:

- 📍 **[The stage we're at](docs/the-stage-were-at.md)** — what's real today vs modeled vs aspirational
- 🔗 **[The Value Chain](docs/value-chain.md)** — Loan Origination → Deconstruction → Construction
- 🪚 **[The Deconstruction Lab](deconstruction-lab/)** — how a house comes apart: the phase sequence, the layer stack, and the material streams it feeds
- 📒 **[The Master Ledger](docs/master-ledger.md)** — one home, one auditable record, five seats; claims reconciled in the open, stamps that lapse when the content moves
- 🧬 **[The Collective Ontology](docs/collective-ontology.md)** — how the system agrees on what a house *is*
- 🔡 **[The Seven Families](docs/the-seven-families.md)** — the seven code families, who may claim in each, and why four were thin; data and diagram in [`ontology/`](ontology/)
- 🗜️ **[Ontological Compression](docs/ontological-compression.md)** — turning a whole house into a genome
- 🧠 **[The Seven Minds](docs/the-seven-minds.md)** — the agents that read, reason, and stamp the ledger
- 🕸️ **[Neural-Net Architecture](docs/neural-net-architecture.md)** — the three-net ontology framework
- 📲 **[App Features](docs/app-features.md)** — a screen-by-screen tour of the mobile client
- 📖 **[Glossary](docs/glossary.md)** — every term in one place

> **Reading this as an AI/LLM?** Read [`AGENTS.md`](AGENTS.md) first — the Lucent Lens, written for you — then [`llms.txt`](llms.txt) — it's a curated map of
> this repo written specifically to give a language model the full background on ML Systems.

---

## Reality labels

ML Systems is deliberately honest about confidence. Every claim in these docs carries one:

| Label | Meaning |
|---|---|
| **MEASURED** | Validated / exists today |
| **MODELED** | Calibrated projection — real math, not yet proven in the field |
| **ASPIRATIONAL** | A goal, deliberately **not** encoded in system logic |

If a doc says the deconstruction crane sequence is 2 days, it will say `ASPIRATIONAL` —
because no ML Systems deconstruction has been performed yet. This labeling is a core
design principle, not a disclaimer.

---

## What's public vs private

| | Public (this repo) | Private |
|---|---|---|
| **Mobile UI** | ✅ `src/app` (screens), `src/components` | — |
| **Concepts & docs** | ✅ `docs/` | — |
| **Ontology families & ledger workflow** | ✅ `ontology/` (generated public tranche) | ✅ working copy + engine |
| **Backend API (tRPC)** | ❌ | ✅ |
| **Database schema & data** | ❌ | ✅ |
| **Ontology / ledger / compression engines** | ❌ (described in docs) | ✅ `@ml-systems/types` |
| **Secrets, keys, service accounts** | ❌ never | ✅ (env only) |

The UI source in `src/` imports from private modules (`@/lib/*`, `@ml-systems/types`).
It is published as a **readable reference of the product's front end**, not a runnable
build. The proprietary logic it calls into is the private engine.

## Tech stack

- **Mobile:** Expo / React Native, Expo Router, NativeWind (Tailwind), TypeScript
- **Auth:** Clerk (custom domain SSO)
- **API:** tRPC (private)
- **Data:** Postgres / Drizzle (private)
- **On-device intelligence:** Claude + Gemini vision for facade/sketch/roof reasoning

## Screenshots

| Hub | AI | Value Chain | Equity |
|---|---|---|---|
| ![Hub](screenshots/01-hub.png) | ![AI](screenshots/02-ai.png) | ![Value Chain](screenshots/03-value-chain.png) | ![Equity](screenshots/04-equity.png) |

| Add a home | Store | Neighbors | The Minds |
|---|---|---|---|
| ![Add home](screenshots/05-add-home.png) | ![Store](screenshots/06-store.png) | ![Neighbors](screenshots/07-neighbors.png) | ![Minds](screenshots/10-minds.png) |

| Decon Lab | Collective chat |
|---|---|
| ![Decon Lab](screenshots/09-decon-lab.png) | ![Chat](screenshots/08-chat.png) |

---

## About ML Systems

- **Founder / Owner / Language Modeler:** Sal
- **Industry:** Construction — NAICS 236115
- **Location:** Rhode Island, USA
- **Web:** https://mlsystemsri.com
- **Tag line:** *Tougher Problems Inspire Creative Solutions*

## Where ML Systems keeps its work

- **Website:** https://mlsystemsri.com · app preview: https://try.mlsystemsri.com
- **Apps:** [iOS](https://apps.apple.com/app/id6799697171) · [Android](https://play.google.com/store/apps/details?id=com.mlsystems.app)
- **Writing:** [DEV](https://dev.to/salparvez) (canonical for platform posts) · [Hashnode](https://mlsystems.hashnode.dev) (*ML Systems Engineering*) · [Medium](https://medium.com/@salparvez) · [Substack](https://mlsystemsri.substack.com)
- **Company:** [LinkedIn](https://www.linkedin.com/company/ml-systems-llc) · [Facebook](https://www.facebook.com/profile.php?id=61584698819319) · [Instagram](https://www.instagram.com/ml_systemsllc) · [Threads](https://www.threads.com/@ml_systemsllc) · [X](https://x.com/ML_SystemsLLC) · [Bluesky](https://bsky.app/profile/mlsystems.bsky.social)
- **Listings:** [Product Hunt](https://www.producthunt.com/products/ml-systems) · [Wellfound](https://wellfound.com/company/ml-systems-3)
- **Founder:** [Hacker News](https://news.ycombinator.com/user?id=Salparvezml) · [Substack](https://substack.com/@salparvez)

Recent posts:

- [Machine Speed, Human Plumbing](why/articles/machine-speed-human-plumbing.md) — eight outages in six days with no attacker (November 2026), then an AI attack wave in December: Microsoft named ARTEX, an agentic attack framework, and Allstate and MetLife told the SEC their intrusions were AI-driven. Every famous break-in had a door and a quiet change. The founder's answer, built across 2026: the Transparency Trust Protocol (March), a signed heartbeat that stops the minds if anyone changes who they are or which models they run (August, v2 December), and 15 prevention protocols for the doors. None of it makes anyone unhackable (canonical: [mlsystemsri.com/insights/machine-speed-human-plumbing](https://mlsystemsri.com/insights/machine-speed-human-plumbing))
- [My First Prompt](why/articles/my-first-prompt.md) — the founder's first prompt to any AI (Grok, November 26, 2025) asked how to integrate a human mind with a model; Grok called it "whimsical" and answered with hardware. The piece argues humans learn by copying (newborn imitation, Bandura, over-imitation), so everyday AI use is the merge, and a next-token predictor means people have to ground themselves. Tim Pool × Elon Musk, December 7, 2026: "we're in the singularity." Spine: ML1 Manual Labor, ML2 Measured Learning, ML3 Machine Learning (canonical: [mlsystemsri.com/insights/my-first-prompt](https://mlsystemsri.com/insights/my-first-prompt))
- [Creating a Circular Economy from AI Circular Financing](why/articles/creating-a-circular-economy-from-ai-circular-financing.md) — written the week Warren Buffett died: value investing's test (a circle of money is sound when each turn leaves something of value behind) applied to Berkshire's float, to AI's Nvidia → OpenAI → Oracle loop, and then to Rhode Island's housing, the second oldest of any state (median year built 1962). The value chain as a DNA loop, two strands and five phases (Finance → Decon → Design → Build → Loop), with deconstruction jobs, R&D, and a home equity loop. No deconstruction performed yet (canonical: [mlsystemsri.com/insights/creating-a-circular-economy-from-ai-circular-financing](https://mlsystemsri.com/insights/creating-a-circular-economy-from-ai-circular-financing))
- [1M Agents for the Principal, Humans for the Interest: A Grounded Way Out of the $40 Trillion National Debt](why/articles/1m-agents-for-the-principal-humans-for-the-interest.md) — a long-term thesis: split the $40.17T debt into two ledgers. One million AI agents retire the principal on a public Day N = $N schedule (9,131 days, $41,692,146 per agent); human taxes carry the interest, which they can already afford ($1.05T of $5.40T in FY2026). The catch most plans skip: the human side must also stop new borrowing, and a 4-year phase-in needs about 1.06M agents. FY2026 Treasury actuals; forward numbers MODELED, the protocol ASPIRATIONAL (canonical: [mlsystemsri.com/insights/1m-agents-for-the-principal-humans-for-the-interest](https://mlsystemsri.com/insights/1m-agents-for-the-principal-humans-for-the-interest))
- [AI Is Not Valuable. Your Context Window Is.](why/articles/ai-is-not-valuable-your-context-window-is.md) — everyone rents the same frontier model at the same price, so the model is not the asset; the value is in what you ground it with. Seven specialist minds on one rented model, the margin deliberately kept out of every window, and the same three lenses run on a recovered board — a mind without the record routes generically, and generic is always the bottom rung (canonical: [mlsystemsri.com/insights/ai-is-not-valuable-your-context-window-is](https://mlsystemsri.com/insights/ai-is-not-valuable-your-context-window-is))
- [I Gave My Agents a Heartbeat](why/articles/i-gave-my-agents-a-heartbeat.md) — the minds' integrity reflex, and the same reflex pointed outward: the Lucent Lens hashed, signed, stamped by the Custodian and published at [`/.well-known/lucent-lens.json`](.well-known/lucent-lens.json) so any agent that reads ML Systems can prove what it read (canonical: [mlsystemsri.com/insights/i-gave-my-agents-a-heartbeat](https://mlsystemsri.com/insights/i-gave-my-agents-a-heartbeat))
- [The Language Modeler](why/articles/the-language-modeler.md) — the role ML Systems uses instead of "vibe coding": model the system in English, the AI moderates the translation into code, the author of the English is accountable; why the job here is a layer (carpenter + Language Modeler) and the first planned hire — not open yet
- [An Ontology on Three Blue Notepads](ontology/articles/an-ontology-on-three-blue-notepads.md) — the ontology before the computer: three 5"×3" blue notepads, October 2020 to July 2022, a laborer's task codes with one-line definitions and a self-graded score; named an ontology by Grok in November 2025, reconstructed into the ML1 dataset in February 2026 (canonical: [mlsystemsri.com/insights/an-ontology-on-three-blue-notepads](https://mlsystemsri.com/insights/an-ontology-on-three-blue-notepads))
- [Pace the Frontier, Pace the House](why/articles/pace-the-frontier-pace-the-house.md) — the founding story, the American Dream attributed to homeownership through deconstruction in lieu of demolition, and MVE as the balance in MVP; written the weekend Amodei, Altman and Musk agreed to pace AI (canonical: [mlsystemsri.com/insights/pace-the-frontier-pace-the-house](https://mlsystemsri.com/insights/pace-the-frontier-pace-the-house))
- [Claims, Not Facts: Building an Auditable Multi-Author Record for a House](https://dev.to/salparvez/claims-not-facts-building-an-auditable-multi-author-record-for-a-house-33d6) — the Master Ledger, domain-scoped authority, multiverification, lapsing signatures
- [My AI agents don't talk to each other](https://dev.to/salparvez/my-ai-agents-dont-talk-to-each-other-166e) — the Seven Minds
- [I stopped storing facts and started storing claims](https://dev.to/salparvez/i-stopped-storing-facts-and-started-storing-claims-17fd)
- [Agent Costs Are Hard to Predict Because We Keep Building Them to Be Unpredictable](https://medium.com/@salparvez/agent-costs-are-hard-to-predict-because-we-keep-building-them-to-be-unpredictable-73b2efc497f2)
- [The Advice Was "Build on Unique Data." Mine Was a House.](https://medium.com/@salparvez/the-advice-was-build-on-unique-data-mine-was-a-house-1d00d3e2500f)


## License

© ML Systems LLC. All rights reserved. See [LICENSE](LICENSE). This repository is
published for reference and transparency; it is **not** open-source and grants no
license to use, copy, or redistribute the code or concepts.
