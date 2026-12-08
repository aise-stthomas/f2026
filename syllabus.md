# AI Systems Engineering
### University of St. Thomas — Fall 2026

---

## Course description

Most AI projects fail somewhere between the demo and the second month in production.
Not because the model was bad — because the system around it was built on assumptions
that classic software engineering takes for granted and AI systems violate.

This course is about the system, not the model. Its subject is what changes when a
component is stochastic rather than merely buggy, when the specification lives in data
rather than code, when the system decays without anyone editing it, and when the
component takes actions in the world on your behalf.

You will measure, ship and make agentic one live system over the semester — a support-ticket triage and resolution agent — replacing its parts with
your own as the course teaches them. You will also learn to design an AI system out
loud, under time pressure, against an explicit rubric: the skill a design review
demands, and the one a design interview measures.

The governing constraint on this syllabus is in [course-thesis.md](supplemental/course-thesis.md): **every topic must
answer what is different about it because there is a model in the loop.** Topics that
cannot are prerequisites, not lectures.

## Who this course is for

Working professionals in a master's program, hybrid: roughly half in the room, half
online, in the same 3-hour block. The course assumes you have a job where some of this
will be useful on Monday, and that your time is genuinely scarce.

**Prerequisites:** comfortable Python; command line; have trained or called a model
before; can read an HTTP API. **Not required:** software engineering background,
distributed systems background, or any cloud, container, or orchestration experience —
the Systems Toolkit primers close those gaps, and the project scaffold supplies the
infrastructure.

**Workload cap: 5 hours per week outside class.** About 1.5 hours of reading and 3.5
hours of project work on average. Projects are sized to this and the hour targets are
published with each spec. If you are consistently over, that is a bug in the course;
report it.

**Cost to you: $0.** The projects run on an AWS Academy Learner Lab account, provided
by the course with a $50 semester budget and no card, and the Gemini free tier. See
[projects.md](https://aise-stthomas.github.io/projects) for the account setup and the budget rules.

## Learning outcomes

By the end of this course you will be able to:

1. **Design** an AI system end to end against explicit requirements, and defend the
   design in a review — including passing an AI system design interview.
2. **Reason about stochastic components** as a distribution rather than a defect, and
   build systems that remain correct while a component is wrong.
3. **Build an evaluation harness** with slices, a measured noise floor, and a validated
   judge — for single-shot models *and* for multi-step agent trajectories — and gate a
   release on it.
4. **Treat data and context as engineering artifacts** with contracts, provenance, and
   consistency guarantees.
5. **Explain and implement the agent mechanism from scratch** — the loop, tool dispatch
   over a real capability protocol, context management, durable execution — without a
   framework.
6. **Reason about the integration and trust layer**: discovery, description, invocation,
   versioning, and three-party authorization — with current protocols as instances, not
   the subject.
7. **Threat-model and harden an agentic system**, including prompt injection, the
   confused-deputy problem, and containment.
8. **Operate a live AI system**: trace it, detect drift, define SLOs on a probabilistic
   system, and run an incident.

---

## The design framework

Introduced in Week 1, used every week, and the rubric for both exams. Level descriptors
for each step are published in [rubric.md](https://aise-stthomas.github.io/rubric).

| # | Step | Deepened in |
|---|---|---|
| 1 | **Scope & requirements** — users, decisions, functional/nonfunctional, scale, latency budget, cost budget | Week 2 |
| 2 | **Frame the AI task** — what decision the model makes, the I/O contract, whether it should be a model at all | Week 2 |
| 3 | **Metrics** — business metric → online proxy → offline metric, plus guardrails | Weeks 2–3, 6 |
| 4 | **Data** — sources, labels, freshness, privacy, feedback loop | Week 4 |
| 5 | **High-level architecture** — components, data flow, where the model lives, sync vs async | Weeks 3–6, one archetype a week |
| 6 | **Deep dive** — retrieval and ranking, the agent loop, the integration layer | Weeks 5–6, 8–11 |
| 7 | **Failure, scale & operations** — what breaks, monitoring, drift, rollout, cost at scale | Weeks 9–11 |

## Weekly structure

A 3-hour block, hybrid, built for people who worked all day:

| Time | Segment |
|---|---|
| 0:00–0:10 | **Failure of the Week** — one real, documented AI system failure, analyzed against the framework. Which step did they skip? |
| 0:10–1:20 | **Lecture** (~70 min, with a break) |
| 1:20–2:00 | **Design Studio** — build a design in pairs, then review it as a group against the rubric |
| 2:00–3:00 | **Lab** — read-and-run, finishable in the hour, independent of the projects |
| after | **Homework** — 10 multiple-choice questions, ~20 minutes, on the studio scenario and the lab. Assigned after the block; due before the next one. |

**Labs and projects are different things.** Labs are in-class, one per week, tuned to
that week's lecture, and independent of each other — you read well-commented code, run
it, and poke at it. Projects are outside class, cumulative, and build one system.
Lecture order serves the labs; project order serves the build. Neither constrains the
other.

The Studio is a new design every week, of that week's kind of system.

## The project, in one paragraph

Over three projects you build a support-ticket triage and resolution system. You measure
one model call (P1), ship it as a service behind a public API (P2), and turn it into an
agent that acts (P3). Each project ships with the reference solution for the previous one,
so nobody builds on a broken base. Each project's own repository holds its specification.

---

## Schedule

Reading lists the target book chapter and, until those chapters are
drafted, the external reading that substitutes. Reading is capped at ~1.5 hours/week.

### Week 1 — Why AI systems fail differently
**Framework: orientation + steps 1–2**

*What's different:* Everything downstream follows from one fact — the component returns
a sample from a distribution, not an answer.

- Model-centric vs system-centric thinking; the demo-to-production gap
- Where stochasticity actually comes from: sampling, and temperature as a systems
  parameter rather than a personality setting
- The four properties: stochastic, data-specified, non-stationary, acting
- System archetypes: batch scoring, online prediction, retrieval assistant, agentic
  workflow, edge
- Hidden technical debt; the AI component as a permanently fallible subsystem
- The design framework; course structure; the scaffold walkthrough

**Design Studio:** *"Design a system that flags fraudulent transactions."* Scope only —
no solution.

**Lab:** *Feel the distribution.* Send one fixed input through the model 100 times and
plot the spread. Then find the slice of the scaffold where it fails 30% of the time.
Also: open your Learner Lab, create your Gemini key, and **set the usage alarms** —
cost is a requirement, and you configure it on day one.

**Reading:** Book Ch. 1–2 · Sculley et al., *Hidden Technical Debt in ML Systems*;
Zinkevich, *Rules of Machine Learning*.

**Project:** none this week. **P1 is assigned in Week 2.**

---

### Week 2 — Requirements, and measuring AI systems
**Framework: steps 1–3**

*What's different:* You cannot specify "correct." You can only specify a rate, and then
you have to measure it.

- What a model call receives: instructions, messages and roles, as one sequence
- System goals vs model goals; why the accuracy number is not a requirement
- Every requirement is a rate × slice × remainder policy × owner
- The evaluation harness: a golden set, slices, scorers, and a model as a judge
- A measured rate is an estimate: intervals, and why zero failures is not a zero rate
- The noise floor: telling a change from a wobble

**Design Studio:** *A résumé screener rejected a qualified candidate. Write the
requirements it should have had.*

**Lab:** *Can you tell a change from a wobble?*

**Reading:** Book Ch. 3–4 · Kaestner, *Machine Learning in Production*, Ch. 6 *Gathering Requirements*, Ch. 7 *Planning for Mistakes*, Ch. 27 *Safety*;
NIST AI RMF core (skim).

**Project: P1 assigned — Measure it.**

---

### Week 3 — Comparing versions, and architecture, part 1
**Framework: step 3, continued; step 5**

*What's different:* every change to an AI system is a comparison between two
stochastic measurements, and the scorer is often a model itself. And inference is slow,
expensive, and capacity-constrained in ways that make "where does the model live" the
dominant architectural decision.

**Measuring AI systems, part 2 (step 3, continued)**

- Comparing two versions: paired differences; why the interval belongs to the unit you
  sampled; "cannot tell" as a result
- The smallest difference a suite can detect; sizing a slice before the experiment;
  multiple comparisons; the regression gate that replaces "tests pass"
- Judging the judges: a rater as an instrument, reliability before validity; agreement
  measures (percent, Cohen's κ, Fleiss' κ, Krippendorff's α, ICC); validity by kind of
  output, including tone and style with no ground truth; correcting a lenient judge's
  rate; where to spend human labels

**Architecture, part 1 (step 5)**

- Where the model lives: precompute, online sync, streaming, async, on-device; the cost,
  latency and capacity arithmetic; tail latency with a model in the loop; the failure
  path; the trade space
- **The determinism boundary**: what the model is allowed to decide, where correctness
  lives, where knowledge lives; the build as one versioned manifest; build or rent
- **The cascade**: candidate generation → ranking → selection, why it exists (cost),
  one architecture with many names, the recall ceiling

**Design Studio:** *Design the support desk.* The ticket system with two models: a
black-box classifier and the language-model triage step; the architecture, the tables,
sync and async per hop, the failure path.

**Lab:** *Put the model behind a URL.* The triage step deployed as a function with a URL
in the Learner Lab; cold start, warm latency, and what a time limit does.

**Reading:** Book Ch. 8–10, 14–15 · Miller, *Adding Error Bars to Evals*;
Huyen, *Designing Machine Learning Systems*, Ch. 7 *Model Deployment and Prediction
Service*; Dean & Barroso, *The Tail at Scale*.

---

> **From Week 4 the schedule is organized by kind of system.** Each week takes one
> system and asks the same three questions: **how is it built** (the architecture),
> **how is its data handled**, and **how is it measured**. The model is treated as a
> black box with a contract and a datasheet; the course builds everything around it.
> Tools are introduced the week a system first needs them. The seven-step framework
> remains the rubric for studios and exams. The studio each week is a fresh design of
> that week's kind of system; the lab builds one piece of it.

### Week 4 — How you build a scoring system
*The churn score: one model, a number for every account, before anyone asks and the moment someone does.*

- **How it is built:** the batch scorer (a DAG with a model in one node; the
  scheduler, the run id, the check, publishing by pointer; cadence as the dial) and the
  online scorer (feature assembly from the request plus a precomputed table; the model
  in process; the threshold as a requirement in a table; the serving log); where the
  two meet. *Introduced: the scheduler, the feature table, the threshold.*
- **How its data is handled:** where data lives around a black-box model; the dataset
  you trained on versus the one you will have; the ways to get data; building the
  dataset as a component (source inventory, instrumentation and the wait, the join and
  its match rate, who may see production data); the tables of an AI system (inference,
  features, labels, the dataset as a frozen query); the point-in-time join; data as
  specification. *Introduced: the inference table, point-in-time correctness.*
- **How it is measured:** precision at *k* on a holdout; recall and precision at the
  threshold, per slice; p99 of the online score; served = recomputed, exactly; the
  pipeline's freshness, completeness and share logged. *Introduced: the holdout, the
  consistency test.*

**Design Studio:** *Design the delivery-time estimate.* **Lab:** *Score every account,
nightly and at the request.* **Reading:** Book Ch. 6, 8 · Sambasivan et al., *Data
Cascades*; Breck et al., *The ML Test Score*. **Project: P1 due.**

---

### Week 5 — How you build a ranking system
*A feed or a search results page: billions of candidates, a few hundred ranked, position decides what gets seen.*

- **How it is built:** candidate generation → filtering → ranking → ordering as one
  architecture with many names; the recall ceiling; embeddings and the two towers; one
  approximate-nearest-neighbour index worked in full (the inverted file) and what a
  vector database adds; what is precomputed and what is scored at the request.
  *Introduced: the index, the vector database, the ranker.*
- **How its data is handled:** the serving log as the training set (what was shown, in
  what position, what happened); clicks as labels and what they are not; position bias;
  the feedback loop: outputs become inputs. *Introduced: implicit labels, the loop.*
- **How it is measured:** recall@k per stage and NDCG on logged pages, offline; what
  offline measurement cannot see; the A/B test against the A/A floor, interleaving,
  guardrail metrics and the release gate. *Introduced: online experiments, the release
  gate.*

**Design Studio:** *Design the simplified Amazon store front.* **Lab:** Publish the API:
a chat turn and the triage step behind an API gateway, with a public URL and a Swagger
page; call a classmate's. **Reading:** Book Ch. 10, 16, 28 · Covington, Adams & Sargin, *Deep Neural
Networks for YouTube Recommendations*; Kohavi, Tang & Xu, *Trustworthy Online Controlled
Experiments* (selected). **Project: P2 assigned.**

---

### Week 6 — How you build a retrieval-grounded assistant
*An internal question-answering system over a document corpus: the model's knowledge is frozen, and retrieval is how the right knowledge reaches it.*

- **How it is built:** the indexing path (corpus → chunks → index, offline) and the
  request path (query → retrieve → assemble context → generate → cite); the lexical index
  beside the vector index, and hybrid retrieval as the cascade again; the unit of
  retrieval; access control at retrieval time; what the model receives: the
  instructions, examples in the prompt, a precomputed briefing, lookups at the
  request, and the context budget; freshness as a ladder: index it, summarize it, or
  look it up. *Introduced: the lexical index, chunking, hybrid retrieval, the briefing.*
- **How its data is handled:** the corpus as a dataset (provenance, freshness,
  invalidation, permissions); the context as data the model is given; labelling: where
  labels for text come from, the written rule, agreement, cost per label.
  *Introduced: labelling as a pipeline.*
- **How it is measured:** recall@k against a labelled set, per slice, including the
  "answer is not in the corpus" slice, before looking at generated text; groundedness;
  **LLM-as-a-judge, taught in full here**: the judge as an instrument, reliability
  before validity, agreement measures, validity by kind of output, correcting a judge's
  rate. *Introduced: the judge.*

**Design Studio:** *Design the airline's disruption assistant.* **Lab:** Build the runbook index: lexical, then
vector, then hybrid; recall@5 on 20 labelled questions, per slice; validate a judge
against your own labels. **Reading:** Book Ch. 14, 17 · Lewis et al.,
*Retrieval-Augmented Generation*, §1–3; Manning, Raghavan & Schütze, *Introduction to
Information Retrieval*, Ch. 1 and §6.2; Zheng et al., *Judging LLM-as-a-Judge*, §1–3.

---

### Week 7 — Midterm: checkpoint exam and project clinic
**Full block.**

- **0:00–1:15 — Checkpoint exam.** One design prompt, graded against the seven-step
  rubric, half a page per step. Covers Weeks 1–6. See Policies for the rules.
- **1:15–1:30 — Break.**
- **1:30–3:00 — Project clinic.** Structured, not free work time:
  - P2 reference walkthrough and the three most common failures from grading (20 min).
    This is when you receive the reference P2; build P3 on it if yours is shaky.
  - P3 kickoff: read the spec together; run the scaffold's naïve agent against the
    capability server and read its trace; sketch the loop replacement and what the
    checkpoint must contain (30 min).
  - Quota planning: how many trajectory runs your Gemini budget affords before Week 11,
    and therefore how big your trajectory harness can be (15 min).
  - Pair reviews with the instructor, priority to pairs flagged in P2 grading
    (remaining time; others get theirs in Week 8's lab hour).

**Project: P2 due. P3 assigned.**

---

### Week 8 — How you build an agentic chatbot, part 1: the loop
*The support-ticket agent: a model that names actions, and the program around it that takes them.*

- **How it is built:** what the model actually does (a next-token distribution) and
  what everything else is (your program); the loop: render → sample → parse → validate →
  dispatch → append → repeat; a tool call byte by byte; the capability server and its
  description as the model's only knowledge of the tool; error text as a user interface.
  *Introduced: the loop, the capability server.*
- **How its data is handled:** the trace as the system's primary dataset: every run as
  a tree; what to record at each step; the context window as the real state.
  *Introduced: traces as data.*
- **How it is measured:** task success on a trajectory suite; step-level metrics
  (parse rate, tool-call validity, steps per task, cost per task); replay fixtures for
  an agent. *Introduced: trajectory evaluation.*

**Design Studio:** *Design the refund agent.* **Lab:** *Trace the loop.* **Reading:**
Book Ch. 20, 21, 23 · Anthropic, *Building Effective Agents*; a provider's tool-use API,
read as a wire format.

---

### Week 9 — How you build an agentic chatbot, part 2: tool servers, long runs, and a coding agent
*An agent whose tools belong to other teams, whose work is too big for one context, and whose runs outlast the process they started in.*

- **How it is built:** designing a set of tools; workers, where one loop is a tool of
  another; a plan the run writes down; saving a run after every step; idempotency keys on
  actions that must happen once; a person's approval as a row in a table; the Model
  Context Protocol; then a coding agent built from scratch, with its tools, permissions,
  hooks, sandbox and project file. *Introduced: tool servers, workers, durable runs.*
- **How its data is handled:** what enters each context, what is summarized and what is
  dropped; the tables of a larger agent. *Introduced: context as a budget.*

**Design Studio:** *Design the expense audit agent.* **Lab:** *Build a coding agent.*
**Reading:** Book Ch. 18, 19, 22, 24, 26 · Anthropic, *How we built our multi-agent
research system*; the Model Context Protocol specification, the tools page.

---

### Week 10 — How you measure an agent
*One coding agent, and everything you would need to know before trusting it.*

- **Correctness:** success read from the state a run leaves behind; a sandbox that keeps
  the answers out of reach; violations, reported in their own column.
- **Reliability:** can it do this once, or every time: pass@k and pass^k.
- **The path and its cost:** steps, tokens and cost per task; checks on the path.
- **Change:** comparing a new prompt or model, task by task; when the mix of tool calls
  shifts; replay.
- **Robustness and production:** faults injected on purpose; signals when there is no
  answer key; runs labelled by people.

**Design Studio:** *Measure the build-fixing agent.* **Lab:** *Measure the coding agent.*
**Reading:** Cursor, *Reward hacking is swamping model intelligence gains*; Yao et al.,
*τ-bench*.

---

### Week 11 — AI safety, and agents beyond chatbots
*How AI systems cause harm, how we find it first, and what else agents are used for.*

- **Ways harm happens:** mistakes, harmful advice, privacy leaks, misuse and attacks, with
  a real case of each.
- **Red teaming:** trying to make your own system cause harm, by hand and with agents that
  attack agents; why finding nothing is not proof.
- **Prompt injection, in depth:** instructions and data share one channel; three real
  examples (EchoLeak, Comet, Cline); defending with better prompts, detection, a smaller
  blast radius, a person's approval, and testing; attack success rate with its interval.
- **Document intelligence:** a system that reads invoices and pays them: extraction,
  checks in code, choosing a threshold, and the share handled with no person.

**Design Studio:** *Design the insurance claims system*, and
[review questions for the final](lectures/week-11/final-review.pdf).
**Lab:** *Red team the coding agent.* **Reading:** Book Ch. 32, 33 · Willison, *The lethal
trifecta*; Reddy & Gujral, *EchoLeak*; Brave on prompt injection in Comet.
**Project: P3 due.**

---

### Week 12 — Final exam

Tuesday, December 15. Covers the whole course. The
[review questions](lectures/week-11/final-review.pdf) are practice for it.

---

## Assessment

| Component | Weight | Notes |
|---|---|---|
| Weekly homework | 10% | 10 multiple-choice questions, ~20 minutes, assigned after each block and due before the next: applied questions on the studio scenario plus 2–3 that can only be answered by having done the lab. Deliberately quick; you get the full week because you have lives. Lowest score dropped. |
| Projects (3) | 40% | Shared by the three projects. Pairs. |
| Checkpoint exam | 20% | Week 7, in the block. |
| Final exam | 15% | Week 12, Tuesday, December 15. |
| To be announced | 15% | Was the demo and defense. |

The fourth project and the demo and defense are cancelled. The three projects share the
40%. How the demo's 15% is reassigned will be announced.

Labs and studios are not graded directly — there is no TA, and grading them would be
theater. The weekly homework verifies both.

### Projects, briefly

The full specification is in each project's own repository.

| Project | Assigned | Due | What you build | Hours |
|---|---|---|---|---|
| **P1 — Measure it** | Wk 2 | Wk 4 | Eval harness: golden set, slices, noise floor, validated judge, blind-spot register | ~12 |
| **P2 — Ship it** | Wk 5 | Wk 7 | The triage service behind a public API, every inference in a DynamoDB table, and your harness run against the live service on three datasets | ~12 |
| **P3 — Make it act** | Wk 8 | Wk 11 | A refund agent on its own tool servers: the payments server, the agent loop, and the orchestrator that keeps its runs | ~12 |

**The reference-solution rule.** Each project ships with the instructor's solution to
the previous one. If yours is shaky, build on the reference. Nobody cascades.

## Systems Toolkit

Self-paced primers, 20–30 minutes each, released Week 1. Three are required because a
project depends on them; the rest are take-what-you-need.

| Primer | Required for |
|---|---|
| 1. Structured logging, metrics, and tracing | P2 |
| 2. Reading a provider's inference API as a wire format | P3 |
| 3. Delegated authorization: tokens and scopes | P3 |
| 4. Serverless deployment: functions, queues, and a key-value store in 25 minutes | — |
| 5. Containers and images | — |
| 6. Message queues and pub/sub | — |
| 7. DAG orchestrators | — |
| 8. Approximate nearest-neighbor indexes (HNSW and successors) and similarity search | — |
| 9. Reading a container-orchestrator deployment definition | — |

## Policies

**Late work.** Deadlines are real and enforced — permissively. You are working
professionals with jobs and families, and things happen. If you need time, say so —
before the deadline where possible — and you will get it; no explanation required. The
only thing that is not fine is silence: unrequested late work loses 10% per started
week. The weekly homework already has a full week; the dropped lowest score absorbs a
missed one.

**AI tools.** Encouraged — genuinely — on every lab and project. Not permitted on the
two exams. The course does not run a detection apparatus; obvious cases will be
treated as academic dishonesty, and beyond that the exams are designed so that a
generic answer scores as a generic answer. For any project you must be able to explain
any line of your submission in a five-minute live walkthrough. P3 additionally prohibits agent *frameworks* — not AI assistance —
because the point is the mechanism.

**Collaboration.** Labs: collaborate freely. Exams: individual. Pairs do not share code
with other pairs, including during the red team, where you share *findings* and not
exploits until after the debrief.

**Attendance.** Hybrid; both halves attend the same block live. Lecture recordings
posted; the Design Studio is not recordable and is where a third of the learning
happens.

**Cost.** Everything runs on an AWS Academy Learner Lab account and the Gemini free
tier. The usage alarms you set in Week 1 are required. No EC2 instances, NAT gateways,
load balancers, or managed Kubernetes — none are needed, each can consume your $50
budget in days, and an exhausted budget deactivates the lab. See [projects.md](https://aise-stthomas.github.io/projects).

---

## Primary texts

No required purchase. The target text is the book under development alongside this course;
until chapters are drafted, selected chapters from:

- Kaestner, *Machine Learning in Production* (MIT Press) — open lecture notes
- Huyen, *Designing Machine Learning Systems* and *AI Engineering* (O'Reilly)
- Aminian & Xu, *Machine Learning System Design Interview* — for the design drills
- Google *SRE Book* — selected chapters
- Capability-protocol specifications — read as primary sources

Weeks 8–10 require instructor-authored notes; that material does not yet exist in
publishable form elsewhere, which is inconvenient for the semester and ideal for the
book.

> Reading links to be verified and pinned before the semester opens.
