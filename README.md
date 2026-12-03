<p align="center">
  <img src="assets/header.svg" alt="Heman Bonjaq, founder of SATZ Systems. I build AI into a company's daily work, on your data, systems and rules. Your people approve." width="100%">
</p>

<h3 align="center">I build AI into a company's daily work, on its own data, systems and rules.<br>Your people approve. You own it.</h3>

<p align="center">
  Founder of <a href="https://satzsystems.com"><b>SATZ Systems</b></a>, forward-deployed AI engineers.<br>
  <a href="https://satzsystems.com">satzsystems.com</a> · <a href="https://github.com/heman-B/powerhour">Powerhour</a> · <a href="#projects">Projects</a>
</p>

<br>

## Featured: Powerhour

<p align="center">
  <a href="https://github.com/heman-B/powerhour">
    <img src="assets/powerhour-banner.svg" alt="Powerhour: open it, and it dials for one focused hour." width="100%">
  </a>
</p>

**A local Windows app for founders who cold-call.** A rule engine works your B2B call list through your own Android phone for one hour, records your side only, and coaches you before and after every hour.

**The AI is not allowed to invent.** Its output is checked in code: a quote that is not in the record, or a number it made up, and the whole answer is thrown away. Email drafts are never sent; a meeting invite goes out only when you tap it.

[Read the README](https://github.com/heman-B/powerhour#readme) · TypeScript, React 19, Node, SQLite, whisper.cpp · MIT

<br>

## What I build

- **AI with a person in charge.** In Powerhour a rule engine picks who to call and when, the AI writes the review and the proposed next step, and you approve or change it. It is the principle SATZ builds into client work: the AI decides what your policy covers, a named person decides the rest.
- **AI that is checked, not trusted.** Powerhour validates every model answer in code. The [enterprise gateway](https://github.com/heman-B/ai-enterprise-gateway) puts a hash-chained audit log, per-tenant token budgets and German PII redaction between your apps and the model providers.
- **Your data stays where you put it.** Powerhour keeps its database, recordings and transcription on your own machine; the gateway redacts personal data before a request leaves for an external model.
- **Working across the stack.** A mobile app (Expo, Supabase), a document-and-visa prototype (FastAPI, Next.js) and a written playbook for running LLMs in production.

<br>

## Projects

| Project | What it is | Stack |
|---|---|---|
| [**Powerhour**](https://github.com/heman-B/powerhour) | Local Windows app that works a B2B call list through your Android phone for one hour, records your side and coaches you. | TypeScript, React, Node, SQLite |
| [**ai-enterprise-gateway**](https://github.com/heman-B/ai-enterprise-gateway) | One API in front of Anthropic, OpenAI, Gemini and Ollama: cost-based routing, failover, German PII redaction, token budgets, tamper-evident audit log. | Python, FastAPI, Redis, PostgreSQL, Docker |
| [**llm-engineering**](https://github.com/heman-B/llm-engineering) | A written playbook for running LLMs in production: context handling, cost-based model choice, failure patterns and recovery. | Markdown |
| [**APP---EVENTY**](https://github.com/heman-B/APP---EVENTY) | Event-planning mobile app: events, RSVPs, in-event chat, maps, push notifications. | React Native (Expo), TypeScript, Supabase |
| [**VISA---ENGINE**](https://github.com/heman-B/VISA---ENGINE) | MVP for German Blue Card applications: AI document extraction plus a scraped mirror of the Anabin university database. | FastAPI, Next.js, Playwright, Supabase |
<br>

## Stack

<p align="center">
  <code>TypeScript</code> · <code>Python</code> · <code>React</code> · <code>Node.js</code> · <code>Next.js</code> · <code>FastAPI</code> · <code>React Native / Expo</code> · <code>PostgreSQL</code> · <code>SQLite</code> · <code>Supabase</code> · <code>Redis</code> · <code>Docker</code> · <code>Playwright</code> · <code>Tailwind CSS</code> · <code>whisper.cpp</code>
</p>

<br>

<p align="center">
  <a href="https://satzsystems.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/satz-lockup-light.svg">
      <img src="assets/satz-lockup-dark.svg" alt="SATZ Systems" height="22">
    </picture>
  </a>
  <br>
  <sub>SATZ Systems builds AI into your teams' daily work, on your own data, systems and rules.</sub>
  <br>
  <sub><a href="https://satzsystems.com">satzsystems.com</a></sub>
</p>
