# Waleed Iqbal

**Senior software engineer, agentic AI evaluation and agent infrastructure.**

I build the systems that measure whether AI agents actually work. Not the agents
themselves, but the harnesses, environments, and grading pipelines that turn
"it seemed to do the task" into a number you can trust and reproduce.

Most of my production work lives in private and company owned repositories, so this
account is quieter than my day to day. What follows is a description of the problems
I work on and how I approach them.

---

## What agent evaluation actually involves

Evaluating a computer use agent is harder than evaluating a model completion. The
agent takes dozens of actions against a live environment, any of which can fail for
reasons unrelated to model quality. A useful evaluation has to separate "the model
reasoned badly" from "the page loaded slowly" or "the VM drifted from its starting
state." Most of the engineering is in that separation.

### Execution across providers

Agent runners tend to start life coupled to one provider. Tool calling formats differ,
screenshot handling differs, and the action vocabularies do not line up. Generalizing
this means normalizing very different provider behaviours into one trajectory format
that downstream grading can rely on, so a new provider plugs into a shared execution
loop without regressing the existing ones.

I have taken a single provider runner and generalized it across frontier APIs and self
hosted models served through vLLM, running the same task head to head across all of them.

### Verification, and why one signal is never enough

Single signal grading fails in predictable ways. LLM judges are noisy and drift between
runs. DOM assertions are brittle and break on cosmetic markup changes. Exact trajectory
matching punishes agents that solve the task by a different valid route.

The approach that holds up is layered, with independent signals that fail differently:

- **Golden trajectory comparison** against recorded human runs, to establish what the
  task actually requires rather than what we assumed it required
- **LLM based evaluators** for judgement calls that resist mechanical checking
- **DOM and state assertions** for the parts that are mechanically checkable
- **Function based graders** running inside the target environment, for correctness
  that is only visible from the inside

Rubrics and a broad assertion vocabulary sit on top: string, numeric, JSONPath, array,
URL and datetime operators, so task authors can express intent without writing bespoke
grading code every time.

### Environments and reproducibility

Agent evaluation is only meaningful if the starting state is identical every run. That
pushes the work into infrastructure: browser automation and full desktop environments,
prebaked machine images so environment startup is fast and deterministic, and snapshot
plus rerun support so a new verifier can be retested against a saved machine state
instead of paying for a fresh model run every time you change a grader.

That last one matters more than it sounds. Iterating on evaluation logic is where the
cost quietly goes if you are not careful.

### Orchestration and reliability

Long running agent tasks are an awkward workload: minutes to hours per task, external
API dependencies, and a hard requirement that no task is ever dispatched twice. Getting
this right means specialized queues rather than one shared pool, database governed
dispatch with atomic claims, advisory and row level locks, distributed leases,
watchdogs for tasks that die without reporting, and recovery sweeps for the failures
nobody anticipated.

---

## Stack

- **Backend** Python, FastAPI, Django, Celery, Redis, PostgreSQL
- **Frontend** React, Next.js, TypeScript, Electron
- **Infrastructure** Docker, Kubernetes, GKE, AWS, GCP, GitLab CI/CD
- **Agents and evaluation** Playwright, OSWorld, WebArena, vLLM
- **Observability** Prometheus, Flower

---

## Background

Currently a Python developer on an agentic AI evaluation platform, working across the
full pipeline: execution, grading, reviewer tooling, and delivery.

Before that, three years at Softaims, promoted from associate to senior engineer, leading
client facing teams across Ruby on Rails, Django, React and Next.js products, and
building a large scale data extraction platform running thousands of concurrent crawlers.

BS Computer Science, FAST National University of Computer and Emerging Sciences.

---

## Elsewhere

- LinkedIn: [waleed-iqbal-208a97a3](https://www.linkedin.com/in/waleed-iqbal-208a97a3)
- Email: waleediqbal28@gmail.com

Open to senior remote roles, and to relocation with visa sponsorship.
