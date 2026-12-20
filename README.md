# AI Security Fundamentals

A standalone, offline study and reference app for securing, governing, risk-managing and auditing AI. It covers:

- **ISACA AAISM** (Advanced in AI Security Management)
- **ISACA AAIR** (Advanced in AI Risk)
- **ISACA AAIA** (Advanced in AI Audit)
- **ISACA AAIG** (Advanced in AI Governance; launches 2 February 2027)
- **IAPP AIGP** (AI Governance Professional)
- **ISC2 AI Security certification** (pilot exam; final name and launch to be announced)
- **CompTIA SecAI+** (exam CY0-001, live since 17 February 2026)
- **CSA TAISE** (Trusted AI Safety Expert certificate, Cloud Security Alliance with Northeastern University, live since 22 October 2025)
- **EC-Council C|RAGE** (Certified Responsible AI Governance & Ethics, exam 612-51, launched 10 February 2026; ANAB-accredited under ISO/IEC 17024)
- **OWASP Top 10 for Agentic Applications (2026)** and **OWASP Top 10 for LLM Applications (2025 and 2026)**

All facts were first checked against primary sources on 19 December 2026, and the whole app was re-verified on **20 December 2026**. Each framework page and case study links to its source.

> This is an independent study aid. ISACA, IAPP, ISC2, CompTIA, the Cloud Security Alliance, EC-Council, OWASP and MITRE have not endorsed it and it has no affiliation with them. All quiz questions are original practice items, not real exam questions. The tools are learning aids, not legal advice.

---

## Quick start

1. Open `ai-security-fundamentals.html` in any modern browser (Chrome, Edge, Safari or Firefox).
2. That's it. There is no install and no server, and it makes no network calls.

**Prefer to read offline or print?** `ai-security-fundamentals.pdf` (211 pages, with bookmarks) and `ai-security-fundamentals.epub` (for Apple Books, Kobo and other e-readers) hold the same reference content: credentials, modules, OWASP lists, frameworks, MITRE ATLAS in summary, case studies, drills, all 335 practice questions with an answer key, and the glossary. Mock exams, flashcards and the interactive tools work only in the app.

Your progress is saved only in that browser, in local storage. To move it to another device, use **About & sources → Export progress**, then **Import progress** on the other device.

---

## What's inside

| Area | Contents |
|---|---|
| **Dashboard** | Your progress, all nine exam outlines with domain weights and subdomains, exam facts and exam-day tips |
| **Learning modules** | 16 modules from AI foundations to deployment, each tagged by cert, with an "exam lens" box |
| **OWASP Agentic Top 10** | ASI01–ASI10 with scenarios, mitigations, LLM Top 10 mapping and a least-agency control checklist |
| **OWASP LLM Top 10** | 2026 edition side by side with 2025 |
| **Threats & controls** | Attack classes (NIST AI 100-2 E2025 taxonomy) with the matching controls |
| **MITRE ATLAS matrix** | The full ATLAS knowledge base (release 2026.11): 16 tactics, 137 techniques, 98 sub-techniques, 44 mitigations and 85 case studies. Search and filter by platform and maturity, then click through to descriptions, how each mitigation applies, and step-by-step attack procedures. ATLAS IDs anywhere in the app link into it |
| **Framework library** | 28 source-linked pages covering laws, risk frameworks, ISO standards and security frameworks. Each page has its issuer, status, structure, the certs that use it and the date it was checked |
| **Cert crosswalk** | Where each theme appears in AAISM, AAIR, AAIA, AAIG, AIGP and ISC2 AI Security, plus a NIST AI RMF / ISO 42001 / EU AI Act mapping |
| **Case studies** | 10 verified real-world incidents, each mapped to OWASP, ATLAS and framework items |
| **Architecture diagrams** | An LLM app that retrieves documents and calls tools, and a multi-agent system. Both mark trust boundaries and number each threat point |
| **Data flow builder** | The AIGov AI governance data flow builder. Draw an AI system's components, flows and zones (personal data, trust boundary, high-risk, human oversight), or start from a template. The Review tab flags gaps with citations to the EU AI Act, GDPR, ISO/IEC 42001 and 27001, NIST AI RMF, OWASP and Canadian privacy law. Saves, opens and exports (governance report, SVG, PNG, JSON). Desktop and tablet; on phones, use Open full screen |
| **Interactive tools** | EU AI Act classifier, AI risk scenario builder (heat map plus a register with CSV export), and a checklist for new AI uses |
| **Flashcards** | 165 glossary terms with spaced repetition (1, 3, 7, 14 and 30-day intervals) |
| **Practice quiz & mock exams** | 335 scenario questions. Practice mode and exam mode, plus **timed mock exams for each cert, weighted by domain**, with a score per domain |
| **Scenario drills** | 12 hands-on drills: indirect injection with image exfiltration, refund-tool abuse, MCP tool poisoning, a confused-deputy HR bot, a coding agent running a shell command, memory poisoning, a multi-agent payment fraud, system-prompt leakage, RAG poisoning, training-data poisoning, model extraction and denial of wallet. Find where the attack enters and where harm happens in a simulated agent trace, pick up to three controls, then replay the attack. The debrief scores you out of 5, labels each control as deterministic, probabilistic or detective, and maps the drill to OWASP and MITRE ATLAS |
| **Hands-on tasks** | 5 performance-based tasks in the style of CompTIA SecAI+: read AI gateway logs, configure a gateway policy, match attacks to compensating controls, order an AI incident response, and choose protections for a training data set. Scored with explanations |
| **Weak areas** | Your quiz and mock results grouped by the exam domains of any cert, with your weakest topics and links to the module, targeted questions and drills |
| **What's changed** | The app changelog, plus a watch list of upcoming changes (AAIG outline, ISC2 launch, SecAI+ retirement, ATLAS and OWASP releases, EU AI Act milestones) |
| **Printable handbook** | Every module, exam outline, OWASP list and glossary term on one page, ready to print or save as PDF (about 44 pages) |
| **Study plans & cheat sheets** | A six-week plan and a printable one-page cheat sheet for each cert, with an eligibility warning up front for certs that have a prerequisite (for example, AAISM needs an active CISM or CISSP) |
| **Glossary** | A searchable version of the 165 terms |

### Frameworks covered

- **Laws and regulation:**
  - EU AI Act, as amended by the Digital Omnibus, Reg. (EU) 2026/1744
  - GDPR
  - EU Product Liability Directive 2024/2853
  - Council of Europe AI Convention
  - Canada, including OSFI E-23 and Québec Law 25
  - US federal and state, including Colorado SB 26-189
  - Asia: Korea, China and Japan
- **Risk and governance:**
  - NIST AI RMF, all 19 categories
  - NIST AI 600-1
  - OECD AI Principles
  - Model risk management
  - IIA AI Auditing Framework
  - Singapore Model AI Governance Framework for Agentic AI
- **Standards:** ISO/IEC 42001 (including all 38 Annex A controls), 22989, 23894, 42005, 42006 and 27090.
- **Security:**
  - NIST AI 100-2
  - MITRE ATLAS (release 2026.11; full interactive matrix)
  - OWASP LLM and Agentic Top 10s
  - NIST Cyber AI Profile and SP 800-53 overlays
  - NIST SP 800-218A
  - CSA AI Controls Matrix v1.1
  - CSA MAESTRO
  - Google SAIF
  - NCSC/CISA secure AI guidelines
  - ETSI EN 304 223 (formerly TS 104 223)
  - AI Data Security guidance (May 2025)

---

## Keyboard shortcuts

| Where | Keys |
|---|---|
| Anywhere | `/` or `Ctrl`/`⌘` + `K` search the whole app · `↑` / `↓` choose · `Enter` open · `Esc` close |
| Flashcards | `Space` flip · `←` / `→` move · `K` know it · `L` still learning |
| Quiz and mock exams | `1`–`4` answer · `Enter` next |

---

## Notes and limitations

- **AAIG** launches on 2 February 2027. ISACA has not yet published its exam content outline, question count, domain weights or scoring. The app uses its three named practice areas: AI Enterprise Governance; Data and AI Architecture Principles; and AI Enterprise Integration and Performance Monitoring. Mock exams assume 90 questions in 150 minutes (the beta exam's time) and split them evenly across the three areas. The topics listed under each area come from ISACA's area descriptions and published training outlines, not an official outline.
- **ISC2 AI Security** uses the Pilot Exam Outline effective 26 October 2026: 6 domains (10/17/19/18/19/17%), 160 items in 3 hours, linear. ISC2 will announce the name, pricing and launch after the pilot.
- **AIGP domain weights** are approximate. They are derived from the question ranges in Body of Knowledge v2.1 (effective 2 February 2026).
- **AAISM question count and timing** come from training-provider summaries, because ISACA's public pages don't state them. Confirm with ISACA, IAPP or ISC2 before booking.
- **Mock exam length:** full-length mocks now match each real exam's length and are fully weighted by domain for all nine credentials: 90 questions for the ISACA certs, 100 for AIGP, 160 for ISC2 AI Security, 60 for SecAI+ and 60 for TAISE (6 per module, 120 minutes), and 100 for C|RAGE. Mocks are multiple-choice only; SecAI+ also has performance-based tasks, which the Hands-on tasks section practises. AAIG uses an even split until ISACA publishes weights.
- **Accessibility:** checked with axe-core against WCAG 2.1 AA on every view in light and dark mode, with no violations. The embedded data flow builder is a separate tool and was not part of that audit.
- **Regulatory dates change.** Check the "checked" date on each framework page against the linked source.

---

### Updating the data flow builder

Edit `src/AIGov.html` and test it on its own. Then regenerate `07d-aigov.js`, which wraps the HTML as a JavaScript string, and rebuild. Any `</` in the HTML must be written as `<\/` inside the string, or the page breaks. The generator below does this:

```bash
python3 -c "import json;h=open('AIGov.html').read();t=open('07d-aigov.js').read();i=t.index('const AIGOV_HTML=');j=t.index(';\nfunction builder');open('07d-aigov.js','w').write(t[:i]+'const AIGOV_HTML='+json.dumps(h,ensure_ascii=False).replace('</','<\\/')+t[j:])"
```

### Updating MITRE ATLAS

When MITRE publishes a new release, download `dist/v6/ATLAS-<version>.yaml` from [mitre-atlas/atlas-data](https://github.com/mitre-atlas/atlas-data). Then regenerate the data file and rebuild:

```bash
python3 -I atlas-gen.py ATLAS-<version>.yaml 03d-atlas-data.js
```

The script stops if MITRE changes the set of tactics. If that happens, update the tactic order at the top of `atlas-gen.py`.

---

## Third-party content

- **AIGov data flow builder** is the repository author's own work. It is included unmodified and covered by this repository's licence.
- **MITRE ATLAS** data is © 2021–2026 MITRE and is used under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). The data is unmodified apart from format conversion. Each ATLAS page in the app links back to atlas.mitre.org.
- OWASP Top 10 lists are © OWASP Foundation (CC BY-SA 4.0). Names of laws, standards and frameworks belong to their issuers.

---

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE](NOTICE) for attributions.

---

## Privacy

All data stays in your browser: completed modules, flashcard schedule, quiz history, scenario drill scores, risk register and theme. Nothing is sent anywhere. **Reset all progress** on the About page clears it.

---

## Editing and rebuilding

The app is built from source parts in `src/`. Edit those, then rebuild:

```bash
cd src
cat 01-head.html 03-reference.js 03b-frameworks.js 03c-frameworks2.js 03d-atlas-data.js 02-certs-modules.js 02b-newcerts.js 02c-secai.js 02d-taise.js 02e-crage.js \
    04-glossary.js 04b-glossary2.js 05-quiz.js 05b-quiz2.js 05c-quizfix.js 05d-quiz3.js 05e-quiz4.js 05f-quiz5.js 05g-quiz6.js \
    07-features.js 07b-newcerts.js 07c-atlas.js 07d-aigov.js 07e-drills.js 07f-secai.js 07g-prereq.js 07h-labs.js 07i-progress.js 07j-changes.js 07k-taise.js 07l-crage.js 07m-search.js 06-app.js \
    > ../ai-security-fundamentals.html
```

| File | Holds |
|---|---|
| `01-head.html` | HTML shell, CSS (dark and light themes, mobile and print styles), sidebar navigation |
| `03-reference.js` | OWASP Agentic and LLM lists, threats, EU AI Act tiers and timeline, crosswalk |
| `03d-atlas-data.js` | MITRE ATLAS data, generated from MITRE's official release by `atlas-gen.py` |
| `03b-frameworks.js`, `03c-frameworks2.js` | Framework library pages, NIST AI RMF categories, ISO 42001 Annex A, ATLAS tactics |
| `02-certs-modules.js` | Cert outlines and exam facts, the 16 learning modules |
| `02b-newcerts.js` | AAIG and ISC2 AI Security outlines, module lenses and crosswalk columns |
| `02c-secai.js` | CompTIA SecAI+ (CY0-001) outline, module lenses and crosswalk column |
| `02d-taise.js` | CSA TAISE facts, its 10 modules, module lenses and crosswalk column |
| `02e-crage.js` | EC-Council C\|RAGE facts, its five blueprint domains, module lenses and crosswalk column |
| `04-glossary.js`, `04b-glossary2.js` | Glossary and flashcard terms |
| `05-quiz.js`, `05b-quiz2.js`, `05d-quiz3.js`, `05e-quiz4.js`, `05f-quiz5.js`, `05g-quiz6.js` | Question bank (`{q, o[4], a, e, c[], t}`) |
| `05c-quizfix.js` | Revised options that keep the correct answer from standing out by length |
| `07-features.js` | Case studies, mock exam logic, tools, diagrams, study plans, spaced repetition |
| `07e-drills.js` | Scenario drills: the control catalog, the 12 drills (trace, entry and harm lines, attack chain, ideal controls, OWASP and ATLAS mappings) and the drill player. Each attack step lists the controls that `stop` it, those that `maybe` catch it, and those that `detect` it |
| `07d-aigov.js` | The AIGov data flow builder, embedded unmodified and run in its own frame. Regenerate it from `AIGov.html` if you change the tool |
| `07c-atlas.js` | ATLAS matrix explorer and the auto-linking of ATLAS IDs |
| `07b-newcerts.js` | Mock exam mapping, study plans and cheat sheets for AAIG and ISC2 AI Security |
| `07f-secai.js` | Mock exam mapping, study plan and cheat sheet for SecAI+ |
| `07k-taise.js` | Mock exam mapping, study plan, cheat sheet, prerequisite and tagging for TAISE |
| `07l-crage.js` | Mock exam mapping, study plan, cheat sheet, prerequisite and tagging for C\|RAGE |
| `07g-prereq.js` | Exam prerequisites for each cert (checked 20 Dec 2026), shown on the dashboard, study plans and mock exam set-up |
| `07h-labs.js` | Hands-on tasks (SecAI+-style performance-based practice) |
| `07i-progress.js` | Weak-areas dashboard |
| `07j-changes.js` | What's changed page (changelog and watch list) and the printable handbook |
| `07m-search.js` | App-wide search: index, search dialog and keyboard shortcuts (off during mock and exam-mode quizzes) |
| `06-app.js` | Helpers, state, router and views. **Must be last**, because it starts the app |

Load order matters:
- `03b` and `03c` must come before `02`, which reads `FRAMEWORKS` when it loads.
- `02b` must come after `02`, and `07b` after `07`.
- `06-app.js` must come last.

When you add questions, give each one a `t` (module id) and a `c` (certs) value. This puts it in the right exam domain for mock exams; `05e-quiz4.js` adds `AAIG` and `ISC2AI` tags to existing questions by rule, `05f-quiz5.js` adds `SECAI`, and `07k-taise.js` adds `TAISE` to every question except audit-technique items. Keep the four options similar in length.

### Rebuilding the PDF and EPUB

The book editions are generated from the built app, so they always match it. The scripts are in `src/book/`. You need Node.js with `playwright-core` and Chrome, Python with `pypdf`, and `pandoc` (3.x).

1. `node gen.js` reads the app's data in Chrome and writes `body.html`.
2. `node make.js` adds the contents and cover, prints the PDF in Chrome and makes the cover image.
3. Merge `cover.pdf` and `out.pdf` (for example with `pypdf`, keeping the outline).
4. Flatten the `<section>` wrappers in `book-epub.html`, then run `pandoc book-epub2.html meta.yaml -t epub3 -o out.epub --toc --toc-depth=2 --split-level=1 --css=epub.css --epub-cover-image=cover.png`.
5. Check the EPUB with EPUBCheck.

The scripts use paths under `/tmp/book` and `/tmp/pw`, so adjust them for your machine.
