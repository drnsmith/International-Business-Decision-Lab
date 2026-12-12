# International Business Decision Lab

**A proposed three-lesson curriculum unit in international business, with a purpose-built digital learning platform**
Dr Natalya Smith

> **Proposed teaching resource, not yet evaluated in the classroom.** Nothing here reports learning outcomes. The evaluation plan is in [docs/design-summary.md](docs/design-summary.md).

**Live demonstration:** https://drnsmith.github.io/International-Business-Decision-Lab/

---

## The unit

One application, three distinct lessons, each with its own learning outcomes, student activities and assessment. The lessons follow one fictional New Zealand firm, **Kōwhai Outdoor Co.**, through the same three candidate markets (Australia, Vietnam and Indonesia) and the same real World Bank data, so that students build an internationalisation strategy step by step.

| | Lesson 1 | Lesson 2 | Lesson 3 |
|---|---|---|---|
| **Stage** | Evaluate the evidence | Evaluate the advice | Make and defend a decision |
| **Question** | What do we know about foreign markets? | Whose analysis should we trust, and why? | How should the firm enter a foreign market? |
| **Topic** | International market selection | AI-assisted international business analysis | Foreign market entry strategy |
| **Student activity** | Compare countries, adjust indicator weights and test ranking robustness | Produce a recommendation, then critically evaluate AI advice | Choose a market and entry mode under institutional uncertainty |
| **Key concepts** | Country attractiveness, measurement validity | Information asymmetry, AI reliability | Institutional distance, liability of foreignness, entry modes |
| **Duration** | 60 minutes | 90 to 120 minutes | 80 minutes |
| **Assessment** | Market selection justification | Management memo and AI evaluation | Strategic management report |

The application is the teaching instrument. The innovation is the learning sequence built around it: students move from scrutinising evidence, to scrutinising advice, to making a decision under uncertainty and defending it with theory. Each lesson can also be taught on its own, so the activities fit into existing international business courses without a curriculum redesign.

## Try it

| Page | Link |
|---|---|
| Overview | [Home](https://drnsmith.github.io/International-Business-Decision-Lab/) |
| Lesson 1: Evaluate the evidence | [#select](https://drnsmith.github.io/International-Business-Decision-Lab/#select) |
| Lesson 2: Evaluate the advice | [#advice](https://drnsmith.github.io/International-Business-Decision-Lab/#advice) |
| Lesson 3, Group A: complete information | [#group-a](https://drnsmith.github.io/International-Business-Decision-Lab/#group-a) |
| Lesson 3, Group B: incomplete institutional information | [#group-b](https://drnsmith.github.io/International-Business-Decision-Lab/#group-b) |
| Lesson 3, Group C: AI assessment only | [#group-c](https://drnsmith.github.io/International-Business-Decision-Lab/#group-c) |
| Lesson 3, Group D: conflicting sources | [#group-d](https://drnsmith.github.io/International-Business-Decision-Lab/#group-d) |
| Lecturer page | [#lecturer](https://drnsmith.github.io/International-Business-Decision-Lab/#lecturer) |

Lesson 3 unlock codes for the demonstration: `ADVISE` (stage 4) and `SHOCK` (stage 5). A teaching copy would use different codes.

## Documentation

| Document | Contents |
|---|---|
| [Lesson 1 · Evaluate the evidence](docs/lesson-1-evaluate-the-evidence.md) | Learning outcomes, activity plan, assessment |
| [Lesson 2 · Evaluate the advice](docs/lesson-2-evaluate-the-advice.md) | Learning outcomes, activity plan, assessment |
| [Lesson 3 · Make and defend a decision](docs/lesson-3-make-and-defend-a-decision.md) | Learning outcomes, information conditions, lesson plan, shock events, debrief, assessment |
| [Scenario and data](docs/scenario-and-data.md) | The firm, the country data, sources and how to refresh them |
| [Design summary and evaluation plan](docs/design-summary.md) | The key design choices and how the unit would be evaluated |
| [Theory and references](docs/theory-and-references.md) | International business theory the unit draws on |

The facilitator guide, assessment rubrics and full table of design decisions are held separately and are available to AUT on request. See [LICENSE](LICENSE.md) for the copyright notice.

## Connection to my research programme

The unit comes directly out of my research. My research programme develops and tests ways of measuring international business constructs that are hard to observe directly, such as the quality of a country's institutions, corruption and the uncertainty a foreign firm faces. It also studies how decision-makers use and delegate to AI systems. Each lesson brings one part of that work into the classroom:

- **Lesson 1, measurement.** Institutional quality and market attractiveness are not things a firm can see. They are scores someone has built, and different measures rank the same countries differently. Students meet this problem directly when the ranking changes with the measures they choose.
- **Lesson 2, decision-making with AI.** Whether AI advice reduces information asymmetry or introduces new biases is an open question in my research. Students test it on an AI recommendation of their own.
- **Lesson 3, institutions and strategy.** Institutional distance and the liability of foreignness are the constructs my research measures. Students use them to choose how, not only where, to enter.

The unit draws on the general questions behind my research. It does not present unpublished findings to students.

## How students access it

The application is a single web page. It runs in any browser on a laptop, tablet or phone, needs no installation and no student account, and stores no student data on any server.

1. **Hosting.** The page is published at a public web address, for example on GitHub Pages. AUT's own web hosting can be used instead if the university prefers.
2. **Canvas.** Each lesson's link sits in the week's module in AUT's Canvas course, beside the reading and the assessment brief.
3. **Lesson 3 group conditions.** Each group receives its own link, posted to the matching Canvas group, so students do not see which condition the others have.
4. **Staged reveal.** In Lesson 2, the AI advice appears only after a student locks their own recommendation, and each claim's evidence opens only after a verdict. In Lesson 3, the AI adviser opens only after a group locks its decision and enters the stage 4 code; the shock needs the stage 5 code.
5. **Records.** Each lesson produces a written record that students copy into a Canvas discussion or assignment. Canvas holds the record; the application holds nothing. Progress in Lesson 3 is kept in the student's own browser, so a page reload does not lose a locked decision.
6. **Students who cannot attend.** The links and codes are posted in Canvas after class, with a recorded or written debrief, so students can complete any lesson asynchronously against the same expectations. This extends the asynchronous tutorial design I used at the University of Liverpool.
7. **Fallback.** A printable version of the data, the AI recommendation, the risk briefing and the shock cards is kept for a class where the network fails.

## Inclusive design

- Group roles in Lesson 3 (data analyst, theory lead, AI checker, report writer) let students contribute different strengths.
- Structured steps and record templates give students without quantitative training a clear way into the evidence.
- Treating AI output as something to examine helps students writing in a second language use it without depending on it.
- The scenario can be extended with a case of a Māori-owned exporting firm, developed with colleagues who lead Te Tiriti o Waitangi practice at AUT.
- Every lesson can be completed asynchronously.

## Technical

`index.html` is the whole application: one self-contained web page with no server, no external libraries and no student data stored. Open it in any browser, or publish the repository with GitHub Pages. Country data are real (World Bank, 2025 values, retrieved December 2026). The firm, the AI recommendation, the risk briefing and the shock events are written for teaching and labelled as such in the application.
