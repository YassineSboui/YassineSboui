<a href="https://yassinesboui.vercel.app"><img src="./assets/header.svg" width="100%" alt="Yassine Sboui. Platform and security engineer: full stack from Vue 3 to .NET 10 and PostgreSQL, and the security under it. Tunis, open to opportunities."></a>

<p align="center">
  <a href="https://yassinesboui.vercel.app"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="mailto:sboui.work@gmail.com">sboui.work@gmail.com</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/yassine7sboui/">LinkedIn</a> &nbsp;·&nbsp;
  Hedera HCDA + HCF certified
</p>

Full-stack developer at [NeoLedge](https://www.neoledge.com) in Tunis, where I maintain NeoForm 1.x, a low-code form platform in production with clients, and build on Elise.Studio. I build web platforms on Vue 3 and .NET, and I own the security under them: sign-in, roles and tenant isolation. Every product below has a demo film recorded from the running app and a case study on the [portfolio](https://yassinesboui.vercel.app).

## `01` Live systems, open them now

| System | What it does | Stack | Open |
|---|---|---|---|
| **Tachkilti**<br><sub>`YS-01`</sub> | Football and padel for groups of friends, live in French, English and Tunisian Arabic. Teams drawn level, leagues and cups, anonymous ratings nobody can trace. | Nuxt 4, Vue 3, PostgreSQL | [Live](https://tachkilti.vercel.app) · [Case study](https://yassinesboui.vercel.app/work/tachkilti) |
| **Clinic AI**<br><sub>`YS-02`</sub> | WhatsApp assistant for clinics in seven languages. A price guard discards any reply that quotes a price the clinic never published. | Node.js, SQLite | [Live demo](https://novadigital-clinic.onrender.com) · [Case study](https://yassinesboui.vercel.app/work/clinic-ai) |
| **TripMate**<br><sub>`YS-03`</sub> | Travel planner whose budget analysis warns at 75, 90 and 100 % of spend. | Next.js 16, React 19, MongoDB | [Live](https://tripmate-tn.vercel.app) · [Case study](https://yassinesboui.vercel.app/work/tripmate) |
| **WarraChain**<br><sub>`YS-04`</sub> | Product warranties anchored on Ethereum: each repair step is signed on chain, and any record can be re-hashed against the chain, so an edited database row shows up. Two-person academic project. | Solidity, Fastify, React | [Live](https://warrachain.onrender.com) · [Case study](https://yassinesboui.vercel.app/work/warrachain) |
| **Auto-École**<br><sub>`YS-05`</sub> | A driving school in one app, on the web and Android, for the student, the instructor and the office. Hours and skill levels are replayed from the lesson sheets, never stored twice. University team of six. | Flutter, Spring Boot, PostgreSQL | [Live](https://auto-ecole-tn.vercel.app) · [Case study](https://yassinesboui.vercel.app/work/auto-ecole) |

> [!NOTE]
> Clinic AI, WarraChain and Auto-École's API run on free hosting that sleeps; the first visit can take a minute or two.

## `02` In production at NeoLedge

Company code, so no public repo; each case study shows how it works.

<a href="https://yassinesboui.vercel.app/work/elise-studio"><img src="./assets/fig1-request-path.svg" width="100%" alt="Fig. 1: the request path in Elise.Studio. The tenant is checked four times: module membership, EF Core filters, a per-connection interceptor, and FORCE row-level security in PostgreSQL."></a>

| System | What it does | Stack | Read |
|---|---|---|---|
| **Elise.Studio**<br><sub>`YS-06`</sub> | Ten business modules behind one console, including the Forms module that took over the planned NeoForm V2. The tenant is checked four times, down to PostgreSQL row-level security. | .NET 10, Vue 3, YARP, Keycloak | [Case study](https://yassinesboui.vercel.app/work/elise-studio) |
| **NeoLibrary**<br><sub>`YS-07`</sub> | The component library behind Elise.Studio: 40 Vue 3 components whose state classes are pure functions, 939 tests with nothing mounted, and a Blockly editor with 187 block types. | Vue 3, TypeScript, PrimeVue 4, Tailwind | [Case study](https://yassinesboui.vercel.app/work/neolibrary) |

## `03` Open code, read it on GitHub

| System | What it does | Stack | Read |
|---|---|---|---|
| **MRAYAQ**<br><sub>`YS-08`</sub> | Brand site and back office for a Tunisian menswear label, built instead of paying for Shopify. Every order line is priced from the database, never from the browser. | Vue 3, .NET 8, SQL Server | [Repo](https://github.com/YassineSboui/Mrayaq-Commerce-Platform) · [Case study](https://yassinesboui.vercel.app/work/mrayaq) |
| **Talent Bridge**<br><sub>`YS-09`</sub> | CV-to-job matching over 785,741 job postings, with every sub-score and the reason behind it. Lead developer on a team project. | Python, FastAPI, PyTorch | [Repo](https://github.com/YassineSboui/Talent-Bridge) · [Case study](https://yassinesboui.vercel.app/work/talent-bridge) |
| **Symptom triage console**<br><sub>`YS-10`</sub> | Free-text symptoms in, one of 14 conditions out, fully offline. It publishes its weak spot next to its score: 0.894 held-out accuracy, 0.524 recall on an unseen source. | Python, FastAPI, scikit-learn | [Repo](https://github.com/YassineSboui/Medical-Prescription-NLP-System) · [Case study](https://yassinesboui.vercel.app/work/medical-nlp) |

## `04` Trade-off log

Calls I would defend in a design review. Each one cost something, and the cost is written down.

| Call | Rejected | Chose | Cost |
|---|---|---|---|
| `T-01` **Nobody knows who**<br><sub>Tachkilti</sub> | Store the rater, hide the column | Every "who" is an HMAC keyed by a secret the database never holds; notes sealed with AES-256-GCM | The secret can never be rotated once ratings exist |
| `T-02` **Discard the reply**<br><sub>Clinic AI</sub> | Correct the wrong number | Re-extract every price against the clinic's own list; an unlisted figure discards the whole reply | The patient gets "our coordinator will confirm" instead of an answer |
| `T-03` **SSRF filter**<br><sub>Elise.Studio</sub> | Validate the URL | Refuse private-network targets on the resolved IP, in the socket connect callback, closing the DNS-rebinding window | A check on every connection, and a refusal a customer will sometimes see legitimately |
| `T-04` **Replay, don't store**<br><sub>Auto-École</sub> | Hours and skill levels as columns | Replay them from the validated lesson sheets on every read, so one corrected sheet fixes them everywhere | Every read walks the student's whole history |
| `T-05` **Publish the weak score**<br><sub>Triage console</sub> | Ship 0.894 accuracy alone | Publish 0.524 cross-source recall beside it | Cholera reads 0.015, in public |

## `05` Telemetry

<img src="./assets/telemetry.svg" width="100%" alt="Commits per week over the last twelve months, on GitHub and NeoLedge's Azure DevOps. Most of the work is in private repositories, which the public contribution graph does not show.">

Most of it is in private and company repositories, which my public contribution graph does not show.

## `06` Toolchain

<img src="./assets/toolchain.svg" width="100%" alt="Toolchain by layer, from the interface down to delivery.">

<a href="https://yassinesboui.vercel.app"><img src="./assets/title-block.svg" width="100%" alt="Drawn by Yassine Sboui. sboui.work@gmail.com, yassinesboui.vercel.app. Arabic, French and English."></a>
