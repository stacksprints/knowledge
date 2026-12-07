# GitHub Actions — Zero to Hero Handbook

A self-contained, browser-based **enterprise CI/CD preparation guide** that takes any
engineer from "what is a workflow?" to designing production-grade, secure, multi-environment
delivery pipelines on **GitHub Actions**. It documents every workflow object, context, and
keyword, and finishes with two complete enterprise pipeline walkthroughs.

## How to open

Double-click **`index.html`** (or open it in any browser). No install or server needed.
Diagrams and fonts load from public CDNs, so keep internet on for the best experience;
all text/content works offline.

## Contents

| File | Module |
|------|--------|
| `index.html` | Home, what & why, 30-second mental model, zero→hero learning path |
| `01-fundamentals.html` | The complete object model — workflows, jobs, steps, actions, runners, run lifecycle |
| `02-workflow-syntax.html` | Full YAML schema: every top-level, job-level & step-level key, containers, services, outputs |
| `03-events-triggers.html` | All event types & filters — push, pull_request, schedule, workflow_dispatch, workflow_call |
| `04-expressions-contexts.html` | The `${{ }}` language: contexts, operators, functions, default env vars & special files |
| `05-actions.html` | Consuming Marketplace actions safely + building composite / JavaScript / Docker actions |
| `06-runners-environments.html` | GitHub-hosted vs self-hosted runners, deployment environments & protection rules |
| `07-security.html` | Secrets, `GITHUB_TOKEN`, least-privilege permissions, supply-chain hardening, keyless OIDC |
| `08-advanced-patterns.html` | Matrix builds, reusable workflows, caching, artifacts, concurrency, monorepo strategies |
| `09-usecases.html` | Two full enterprise pipelines: Node→AWS ECS (containers) & .NET→Azure (artifact promotion) |
| `10-interview-qa.html` | 35+ interview-grade questions with model answers, basic → advanced |
| `assets/style.css` | Shared theme (responsive, print-friendly) |
| `assets/app.js` | Navigation, Mermaid diagrams, Q&A accordions, copy-code |

## Features

- **Diagrams** — architecture, run lifecycle, OIDC trust, and CI/CD delivery flows (Mermaid.js).
- **Complete object reference** — 100% of the workflow syntax, every context & built-in function.
- **Two enterprise use cases** — container delivery to AWS ECS and artifact promotion to Azure App Service, both with OIDC, least-privilege permissions, and gated environments.
- **Technical Q&A** — click-to-reveal accordions tagged basic / intermediate / advanced.
- **Copy-ready code** — real, runnable YAML workflows and custom action definitions.
- **Print to PDF** — the print stylesheet expands all answers and hides navigation.

Start at `index.html` and follow the modules in order, or jump to any module as a reference.
