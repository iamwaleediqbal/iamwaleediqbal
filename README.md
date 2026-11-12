# Waleed Iqbal

**Senior AI engineer, agent evaluation and LLM apps.**

I build the systems that tell you whether an AI agent actually did the job: test
environments, graders and the pipelines that run them at scale. I also ship LLM
products to real users.

Open to senior remote roles, contract work and relocation with visa sponsorship.

## Products

- **[Anchorly](https://anchorlychat.com)**: AI shopping assistant for Shopify stores.
  Answers only from the store's own catalog and policies, and never invented a product
  or price across 280 products from 7 live stores.
- **[My Quran Companion](https://myqurancompanion.com)**: AI companion that answers from
  the Quran and authentic hadith only. The model picks numbered sources and the app shows
  the text from its own database, and a hadith is used only if it passes every
  authenticity gate (29,360 of 69,408). Free, no ads, in 8 languages, live
  on the web with an Android APK.

## Open source

One evaluation toolkit for computer use agents, in three repos.

- **[agentscore](https://github.com/iamwaleediqbal/agentscore)**: the harness. Grades the
  app's end state, not the route, and rescored 48 runs across 5 models for $0.65.
  [Live demo](https://agentscore-sigma.vercel.app)
  - **[clickmail](https://github.com/iamwaleediqbal/clickmail)**: the mail client agents
    work in, with no grader inside so it can't score itself.
    [Live demo](https://clickmail-sigma.vercel.app/gym)
  - **[polyact](https://github.com/iamwaleediqbal/polyact)**: maps four providers' actions
    into one record in real screen pixels.

## How I approach evaluation

- **Grade the outcome, not the path.** Layered checks that fail differently: golden
  runs, LLM judges, state assertions and graders inside the environment.
- **Same starting state every run.** Prebaked images and snapshots, so a grader change
  is retested without paying for a new model run.
- **No task runs twice.** Atomic claims, locks, leases and watchdogs for long running
  agent work.

## Experience

Software engineer on an agent evaluation platform used by about 500 people daily,
running 2,000+ evaluations on busy days across OpenAI, Anthropic, Gemini and self
hosted models. Before that, three years at Softaims, promoted each year to senior
engineer.

## Stack

Python · FastAPI · LangGraph · Celery · PostgreSQL · Redis · TypeScript · Next.js ·
React · Expo · Playwright · vLLM · Docker · Kubernetes · AWS · GCP

## Contact

[Portfolio](https://waleediqbal.vercel.app) ·
[LinkedIn](https://www.linkedin.com/in/waleed-iqbal-208a97a3) ·
waleediqbal28@gmail.com
