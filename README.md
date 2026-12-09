# AI Systems Engineering
### University of St. Thomas · Fall 2026

**Instructor:** Jim Howard · **Format:** one 3-hour block per week, hybrid ·
**Day, time, and room:** to be announced

[Schedule](#schedule) · [Reading](#reading) · [Syllabus](syllabus.md) · [Supplemental material](supplemental/) ·
[Course site](https://aise-stthomas.github.io/) · [GitHub](https://github.com/aise-stthomas)

---

Most AI projects fail somewhere between the demo and the second month in production.
Not because the model was bad, but because the system around it was built on
assumptions that classic software engineering takes for granted and AI systems violate.

This course is about the system, not the model. You will measure, ship and
make agentic one live system over the semester, a support-ticket triage and resolution
agent, replacing its parts with your own as the course teaches them. You will also learn to design an AI system out loud, under time pressure, against an
explicit rubric. Every topic has to answer one question: *what is different about this
because there is a model in the loop?*

**Who it is for.** Working professionals in a master's program. Prerequisites:
comfortable Python, the command line, you have trained or called a model, you can read
an HTTP API. No cloud, container, or distributed-systems background required.

## How a week works

| Segment | What happens |
|---|---|
| Failure of the Week | One real AI system failure, analyzed against the design framework. |
| Lecture | About seventy minutes, with a break. |
| Design studio | Design in pairs, then review as a group against the rubric. |
| Lab | Read-and-run, finishable in the hour, independent of the projects. |
| Quiz | Ten multiple-choice questions on the studio and the lab, due before the next block. |

## Schedule

| Wk | Date | Topic | Slides | Design studio | Lab | Reading | Project |
|---|---|---|---|---|---|---|---|
| 1 | Tue, Sep 15 | Why AI systems fail differently | [slides](lectures/week-01/slides.pdf) | [Design a system that flags fraudulent transactions](lectures/week-01/studio.pdf) · [answers](lectures/week-01/studio-answers.pdf) | [Feel the distribution](https://github.com/aise-stthomas/feel-the-distribution) | [reading](#reading-week-1) | [AWS setup](supplemental/configuring-aws.md) |
| 2 | Tue, Sep 22 | Requirements, and measuring AI systems | [slides](lectures/week-02/slides.pdf) | [A résumé screener rejected a qualified candidate](lectures/week-02/studio.pdf) · [answers](lectures/week-02/studio-answers.pdf) | [Can you tell a change from a wobble?](https://github.com/aise-stthomas/measure-it/blob/main/LAB.md) | [reading](#reading-week-2) | [P1 assigned: Measure it.](https://github.com/aise-stthomas/measure-it) |
| 3 | Tue, Sep 29 | Comparing versions, and architecture | [slides](lectures/week-03/slides.pdf) | [Design the support desk](lectures/week-03/studio.pdf) · [answers](lectures/week-03/studio-answers.pdf) | [Put the model behind a URL](https://github.com/aise-stthomas/put-the-model-behind-a-url/blob/main/LAB.md) | [reading](#reading-week-3) | P1 continues. |
| 4 | Tue, Oct 6 | How you build a scoring system | [slides](lectures/week-04/slides.pdf) | [Design the delivery-time estimate](lectures/week-04/studio.pdf) · [answers](lectures/week-04/studio-answers.pdf) | [Score every account, nightly and at the request](https://github.com/aise-stthomas/score-every-account/blob/main/LAB.md) | [reading](#reading-week-4) | P1 due. |
| 5 | Tue, Oct 13 | How you build a ranking system | [slides](lectures/week-05/slides.pdf) | [Design the simplified Amazon store front](lectures/week-05/studio.pdf) · [answers](lectures/week-05/studio-answers.pdf) | [Publish the API](https://github.com/aise-stthomas/publish-the-api/blob/main/LAB.md) | [reading](#reading-week-5) | [P2 assigned: Ship it.](https://github.com/aise-stthomas/ship-it) |
| 6 | Tue, Oct 27 | How you build a retrieval-grounded assistant | [slides](lectures/week-06/slides.pdf) | [Design the airline's disruption assistant](lectures/week-06/studio.pdf) · [answers](lectures/week-06/studio-answers.pdf) | [Build the runbook index](https://github.com/aise-stthomas/build-the-runbook-index/blob/main/LAB.md) | [reading](#reading-week-6) | P2 continues. |
| 7 | Tue, Nov 3 | Midterm: checkpoint exam and project clinic | | | | | P2 due. |
| 8 | Tue, Nov 10 | How you build an agentic chatbot, part 1: the loop | [slides](lectures/week-08/slides.pdf) | [Design the refund agent](lectures/week-08/studio.pdf) · [answers](lectures/week-08/studio-answers.pdf) | [Trace the loop](https://github.com/aise-stthomas/trace-the-loop/blob/main/LAB.md) | [reading](#reading-week-8) | [P3 assigned: Make it act.](https://github.com/aise-stthomas/make-it-act) |
| 9 | Tue, Nov 17 | How you build an agentic chatbot, part 2: tool servers, long runs, and a coding agent | [slides](lectures/week-09/slides.pdf) | [Design the expense audit agent](lectures/week-09/studio.pdf) · [answers](lectures/week-09/studio-answers.pdf) | [Build a coding agent](https://github.com/aise-stthomas/build-a-coding-agent/blob/main/LAB.md) | [reading](#reading-week-9) | P3 continues. |
| 10 | Tue, Nov 24 | How you measure an agent | [slides](lectures/week-10/slides.pdf) | [Measure the build-fixing agent](lectures/week-10/studio.pdf) · [answers](lectures/week-10/studio-answers.pdf) | [Measure the coding agent](https://github.com/aise-stthomas/measure-the-coding-agent/blob/main/LAB.md) | [reading](#reading-week-10) | P3 continues. |
| 11 | Tue, Dec 8 | AI safety, and agents beyond chatbots | [slides](lectures/week-11/slides.pdf) | [Design the insurance claims system](lectures/week-11/studio.pdf) · [answers](lectures/week-11/studio-answers.pdf) · [final review questions](lectures/week-11/final-review.pdf) · [answers](lectures/week-11/final-review-answers.pdf) | [Red team the coding agent](https://github.com/aise-stthomas/red-team-the-coding-agent/blob/main/LAB.md) | [reading](#reading-week-11) | P3 due. |
| 12 | Tue, Dec 15 | Final exam | | | | | |

## Reading

Read before the session of the week listed. Each list is assigned at the end of the block
before it. The course book's chapters are listed in the syllabus.

### Week 1 — Why AI systems fail differently
{: #reading-week-1 }

- Sculley et al., *Hidden Technical Debt in Machine Learning Systems*
- Zinkevich, *Rules of Machine Learning*

### Week 2 — Requirements, and measuring AI systems
{: #reading-week-2 }

- Kaestner, *Machine Learning in Production*, Ch. 6 *Gathering Requirements*, Ch. 7 *Planning for Mistakes*, Ch. 27 *Safety*
- NIST AI RMF core (skim)

### Week 3 — Comparing versions, and architecture
{: #reading-week-3 }

- Miller, *Adding Error Bars to Evals* ([arXiv 2411.00640](https://arxiv.org/abs/2411.00640))
- Huyen, *Designing Machine Learning Systems*, Ch. 7 *Model Deployment and Prediction Service*
- Dean & Barroso, *The Tail at Scale*

### Week 4 — How you build a scoring system
{: #reading-week-4 }

- Sambasivan et al., *Everyone wants to do the model work, not the data work: Data Cascades in High-Stakes AI* (2021)
- Breck et al., *The ML Test Score: A Rubric for ML Production Readiness and Technical Debt Reduction* (2017)

### Week 5 — How you build a ranking system
{: #reading-week-5 }

- Covington, Adams & Sargin, *Deep Neural Networks for YouTube Recommendations* (RecSys 2016)
- Kohavi, Tang & Xu, *Trustworthy Online Controlled Experiments* (selected)

### Week 6 — How you build a retrieval-grounded assistant
{: #reading-week-6 }

- Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*, §1–3 ([arXiv 2005.11401](https://arxiv.org/abs/2005.11401))
- Manning, Raghavan & Schütze, *Introduction to Information Retrieval*, Ch. 1 and §6.2 ([free online](https://nlp.stanford.edu/IR-book/))
- Zheng et al., *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*, §1–3 ([arXiv 2306.05685](https://arxiv.org/abs/2306.05685))

### Week 8 — How you build an agentic chatbot, part 1: the loop
{: #reading-week-8 }

- Anthropic, *Building Effective Agents*
- a provider's tool-use API, read as a wire format

### Week 9 — How you build an agentic chatbot, part 2: tool servers, long runs, and a coding agent
{: #reading-week-9 }

- Anthropic, *How we built our multi-agent research system* (2025) ([anthropic.com](https://www.anthropic.com/engineering/multi-agent-research-system))
- The Model Context Protocol specification, version 2026-07-28: the tools page ([modelcontextprotocol.io](https://modelcontextprotocol.io/specification/2026-07-28/server/tools))

### Week 10 — How you measure an agent
{: #reading-week-10 }

- Cursor, *Reward hacking is swamping model intelligence gains* (2026) ([cursor.com](https://cursor.com/blog/reward-hacking-coding-benchmarks))
- Yao et al., *τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains* (2024) ([arxiv.org](https://arxiv.org/abs/2406.12045))

### Week 11 — AI safety, and agents beyond chatbots
{: #reading-week-11 }

- Willison, *The lethal trifecta for AI agents* (2025) ([simonwillison.net](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/))
- Reddy & Gujral, *EchoLeak* (2025) ([arXiv 2509.10540](https://arxiv.org/abs/2509.10540))
- Brave, *Agentic Browser Security: Indirect Prompt Injection in Perplexity Comet* (2025) ([brave.com](https://brave.com/blog/comet-prompt-injection/))

## Supplemental material

| Document | What it is |
|---|---|
| [Course thesis](supplemental/course-thesis.md) | What is different about AI systems, and the gate every topic must pass. |
| [Common system components](supplemental/common-system-components.md) | A one-page vocabulary for AI system designs. |
| [Configuring AWS](supplemental/configuring-aws.md) | The Learner Lab account: getting in, the usage alarms, the rules, and using it for development. |
| [Serverless functions](supplemental/serverless-functions.pdf) | A short primer: what a function is, why a model call lives in one, cold and warm, the time limit, quotas, cost. |
| [EventBridge](supplemental/eventbridge.pdf) | A one-page primer: a clock, a target and an input, and what we use it for. |
| [API gateway](supplemental/api-gateway.pdf) | A one-page primer: a public address for a function, and what sits on either side of it. |

## Projects

Three cumulative pair projects. The first measures one model call, the second ships it as
a service, and the third turns it into an agent. Each
ships with the reference solution to the previous one. Specifications are in the
[projects document](https://aise-stthomas.github.io/projects) on the course site; each
project's own repository holds its `PROJECT.md`, which is the source of truth.

| Project | Assigned | Due | What you build |
|---|---|---|---|
| [P1 — Measure it](https://github.com/aise-stthomas/measure-it) | Wk 2 | Wk 4 | An evaluation harness for the triage step: a golden set with slices, scorers, a judge you validated, the noise floor, one question answered with evidence, and the blind-spot register |
| [P2 — Ship it](https://github.com/aise-stthomas/ship-it) | Wk 5 | Wk 7 | The triage service behind a public API, every inference in a DynamoDB table, and your harness run against the live service on three datasets |
| [P3 — Make it act](https://github.com/aise-stthomas/make-it-act) | Wk 8 | Wk 11 | A refund agent on its own tool servers: the payments server, the agent loop, and the orchestrator that keeps its runs |

## Assessment

| Component | Weight |
|---|---|
| Weekly quizzes | 20% |
| Projects (3) | 40% |
| Checkpoint exam (Week 7) | 20% |
| Final exam (Week 12) | 20% |

The fourth project and the demo and defense are cancelled. The three projects share the
40%.

Policies on late work, AI tools, collaboration, and cost are in the [syllabus](syllabus.md).
