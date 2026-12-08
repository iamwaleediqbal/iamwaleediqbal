# Waleed Iqbal

**Senior AI Engineer. Agent evaluation platforms, RL environments and LLM products.**

At Turing I build the environments and the evaluation platform AI agents are tested
on. Alongside it I take on contract builds: backends, AI agents and evals in Python,
Rails and TypeScript. I have shipped production software since 2021.

Open to contract work, senior remote roles and relocation with visa sponsorship.

## What I can build for you

- **AI agents and LLM features** that answer from your own data and can be checked,
  with tool calling, RAG on pgvector and OpenAI, Anthropic or Gemini behind one interface.
- **Evaluations** for agents and LLM apps: test environments, graders and the pipeline
  that runs them, so you know whether a change made things better.
- **Backends and Shopify apps** in Python (FastAPI, Django, Celery), Ruby on Rails or
  Node and TypeScript, on PostgreSQL and Redis.

## Products

- **[Anchorly](https://anchorlychat.com)**: AI shopping assistant for Shopify stores.
  Answers only from the store's own catalog and policies. Tested on one store of 280
  products from different vendors, it found the right product for 51 of 51 questions
  and never invented a product or price.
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

## Experience

**Turing, Sep 2023 to present.** One of the core engineers on an agent evaluation
platform used by about 500 people daily, running 2,000+ evaluations on busy days
across OpenAI, Anthropic, Gemini and self hosted models. Built its human and AI review
pipeline, which took weekly output from about 100 tasks to 500 to 800, and added VM
checkpoints that cut cost per OSWorld task from about $400 to $50. Before that, built
the environments and gyms agents are trained and tested in.

**Softaims, Aug 2021 to Jul 2024.** Promoted every year from associate to senior
engineer, leading delivery for three client products. Main developer on a multi tenant
Rails SaaS that writes personalized sales emails with OpenAI. Rebuilt a Shopify upsell
app's discounts on the GraphQL API, upgraded it to Rails 7 and made it fast again at
about 250 merchants.

## How I approach evaluation

- **Grade the outcome, not the path.** Layered checks that fail differently: golden
  runs, LLM judges, state assertions and graders inside the environment.
- **Same starting state every run.** Prebaked images and snapshots, so a grader change
  is retested without paying for a new model run.
- **No task runs twice.** Atomic claims, locks, leases and watchdogs for long running
  agent work.

## Stack

Python, FastAPI, Django, Celery, LangGraph, Ruby on Rails, Node.js, TypeScript,
Next.js, React, PostgreSQL, Redis, Playwright, vLLM, Docker, Kubernetes, AWS, GCP,
Shopify apps

## Contact

[Portfolio](https://waleediqbal.vercel.app) |
[LinkedIn](https://www.linkedin.com/in/waleed-iqbal-208a97a3) |
waleediqbal28@gmail.com
