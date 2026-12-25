<div align="center">
  <img src="https://raw.githubusercontent.com/rumeshprasanga66-boop/rumeshprasanga66-boop/main/assets/banner.png" alt="OpenWriter — The open source AI writing agent · Rumesh Prasanga" width="100%" />
</div>

<p align="center">
  [ <a href="#developer">ABOUT</a> ] · [ <a href="#openwriter">OPENWRITER</a> ] · [ <a href="#interface">INTERFACE</a> ] · [ <a href="#capabilities">CAPABILITIES</a> ] · [ <a href="#stack">STACK</a> ] · [ <a href="#repositories">REPOSITORIES</a> ] · [ <a href="#contributions">CONTRIBUTIONS</a> ] · [ <a href="#activity">ACTIVITY</a> ] · [ <a href="#contact">CONTACT</a> ]
</p>

<p align="center">
  <a href="mailto:rumeshprasanga66@gmail.com"><img src="https://img.shields.io/badge/Open%20to%20work-Yes-22c55e?style=flat-square" alt="Open to work" /></a>
  <img src="https://img.shields.io/badge/Location-Timisoara%2C%20Romania-161618?style=flat-square&amp;labelColor=0C0C0E" alt="Location: Timisoara, Romania" />
  <a href="https://github.com/rumeshprasanga66-boop/openwriter/pull/1"><img src="https://img.shields.io/badge/OpenWriter-PR%20%231%20open-161618?style=flat-square&amp;labelColor=0C0C0E" alt="OpenWriter PR #1 open" /></a>
</p>

---

<p><code>01 / IDENTITY</code></p>

## Developer

I'm **Rumesh Prasanga** — a full-stack and AI engineer based in Timisoara, Romania. I build open-source web and AI tools, work on agentic writing systems, and contribute upstream where a small, focused change makes a real difference.

Right now I'm building **OpenWriter**, an open source AI writing agent, and I'm open to work and open-source collaborations on AI and full-stack products.

| | |
| --- | --- |
| **Focus** | AI agents · writing systems · full-stack web applications |
| **Location** | Timisoara, Romania |
| **Portfolio** | [rumeshprasanga66-boop.github.io/portfolio](https://rumeshprasanga66-boop.github.io/portfolio/) |
| **Writing** | [Substack](https://rumesh.substack.com/) |
| **Academic ID** | [ORCID 0009-0009-4662-5595](https://orcid.org/0009-0009-4662-5595) |

---

<p><code>02 / PRODUCT</code></p>

## OpenWriter

> The open source AI writing agent.

OpenWriter is an open source agent that helps you **research, write, and publish** in your browser, desktop, or editor — with free models included, or any model from any provider such as Claude, GPT, and Gemini.

| Field | Detail |
| --- | --- |
| **Project** | OpenWriter |
| **Creator / maintainer** | Rumesh Prasanga |
| **Current work** | [PR #1 — feat: rebrand website as OpenWriter](https://github.com/rumeshprasanga66-boop/openwriter/pull/1) *(open)* |
| **Codebase** | Fork of [anomalyco/opencode](https://github.com/anomalyco/opencode) on branch `openwriter-brand` |
| **Target domain** | `openwriter.ai` (configured in the rebrand PR) |
| **Status** | Brand, marketing copy, docs and brand assets rebranded in an open PR; install packages and binaries still carry upstream names |

<details>
<summary><code>Scope &amp; current limitations of the rebrand PR</code></summary>

- Replaces public branding, wordmarks, favicons, emails, metadata, and social-share assets across the console site and docs.
- Rewrites English product copy around writing workflows: article writing, AI humanization, SEO writing, grammar correction, research, image understanding and generation, editorial workflows, and publishing preparation.
- Preserves pricing, billing, authentication, sessions, and backend APIs from the upstream base.
- Known limitations: `/data` needs a deployed `stats.openwriter.ai` backend, community/GitHub links still point upstream, install commands and binaries still use upstream package names, and some deeper localized copy remains coding-focused.

</details>

---

<p><code>03 / INTERFACE</code></p>

## Product screenshots

Real OpenWriter-branded screens from the `openwriter-brand` branch.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/rumeshprasanga66-boop/openwriter/pull/1">
        <img src="https://raw.githubusercontent.com/rumeshprasanga66-boop/rumeshprasanga66-boop/main/assets/openwriter-workspace.png" alt="OpenWriter workspace screen" width="100%" />
      </a>
      <br /><sub>01 / Workspace</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/rumeshprasanga66-boop/openwriter/pull/1">
        <img src="https://raw.githubusercontent.com/rumeshprasanga66-boop/rumeshprasanga66-boop/main/assets/openwriter-github.png" alt="OpenWriter GitHub screen" width="100%" />
      </a>
      <br /><sub>02 / GitHub</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/rumeshprasanga66-boop/openwriter/pull/1">
        <img src="https://raw.githubusercontent.com/rumeshprasanga66-boop/rumeshprasanga66-boop/main/assets/openwriter-vscode.png" alt="OpenWriter editor screen" width="100%" />
      </a>
      <br /><sub>03 / Editor</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/rumeshprasanga66-boop/openwriter/pull/1">
        <img src="https://raw.githubusercontent.com/rumeshprasanga66-boop/rumeshprasanga66-boop/main/assets/openwriter-splash.png" alt="OpenWriter splash screen" width="100%" />
      </a>
      <br /><sub>04 / Splash</sub>
    </td>
  </tr>
</table>

---

<p><code>04 / CAPABILITIES</code></p>

## Main capabilities

Capabilities documented in the [OpenWriter rebrand PR](https://github.com/rumeshprasanga66-boop/openwriter/pull/1):

| # | Capability | Description |
| --- | --- | --- |
| 01 | **Article writing** | Draft long-form articles from a brief, an outline, or a rough idea |
| 02 | **AI humanization** | Rewrite AI drafts in your voice while preserving meaning and facts |
| 03 | **SEO writing** | Build search briefs, metadata, and structured drafts in one pass |
| 04 | **Grammar correction** | Fix grammar, clarity, and consistency without flattening your style |
| 05 | **Content and domain research** | Gather sources, domain context, and audience notes before the first sentence |
| 06 | **Image understanding and generation** | Read screenshots, charts, and references, then generate supporting images |
| 07 | **Editorial workflows** | Move drafts through review, humanization, and publishing preparation |
| 08 | **Model flexibility** | Free models included, or connect Claude, GPT, Gemini and other providers |

```text
$ openwriter --workflow
  research  ->  outline  ->  draft  ->  review  ->  humanize  ->  publish
```

---

<p><code>05 / STACK</code></p>

## Technology stack

<p align="left">
  <img src="https://img.shields.io/badge/TypeScript-161618?style=flat-square&amp;logo=typescript&amp;logoColor=F1ECEC&amp;labelColor=0C0C0E" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-161618?style=flat-square&amp;logo=react&amp;logoColor=F1ECEC&amp;labelColor=0C0C0E" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-161618?style=flat-square&amp;logo=nextdotjs&amp;logoColor=F1ECEC&amp;labelColor=0C0C0E" alt="Next.js" />
  <img src="https://img.shields.io/badge/Node.js-161618?style=flat-square&amp;logo=nodedotjs&amp;logoColor=F1ECEC&amp;labelColor=0C0C0E" alt="Node.js" />
  <img src="https://img.shields.io/badge/Python-161618?style=flat-square&amp;logo=python&amp;logoColor=F1ECEC&amp;labelColor=0C0C0E" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-161618?style=flat-square&amp;logo=fastapi&amp;logoColor=F1ECEC&amp;labelColor=0C0C0E" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Tailwind-161618?style=flat-square&amp;logo=tailwindcss&amp;logoColor=F1ECEC&amp;labelColor=0C0C0E" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Prisma-161618?style=flat-square&amp;logo=prisma&amp;logoColor=F1ECEC&amp;labelColor=0C0C0E" alt="Prisma" />
  <img src="https://img.shields.io/badge/PostgreSQL-161618?style=flat-square&amp;logo=postgresql&amp;logoColor=F1ECEC&amp;labelColor=0C0C0E" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-161618?style=flat-square&amp;logo=redis&amp;logoColor=F1ECEC&amp;labelColor=0C0C0E" alt="Redis" />
  <img src="https://img.shields.io/badge/Docker-161618?style=flat-square&amp;logo=docker&amp;logoColor=F1ECEC&amp;labelColor=0C0C0E" alt="Docker" />
  <img src="https://img.shields.io/badge/PyTorch-161618?style=flat-square&amp;logo=pytorch&amp;logoColor=F1ECEC&amp;labelColor=0C0C0E" alt="PyTorch" />
</p>

| Layer | Technologies |
| --- | --- |
| **Languages** | TypeScript · JavaScript · Python · Java · SQL |
| **Frontend** | React · Next.js · Tailwind CSS · shadcn/ui · Framer Motion |
| **Backend** | Node.js · FastAPI · Django/DRF · Express |
| **AI / ML** | LLMs · RAG · LangChain · PyTorch · MCP · prompt engineering |
| **Data & infra** | PostgreSQL · Prisma · MongoDB · Redis · Docker · GitHub Actions · Vercel |
| **OpenWriter base** | TypeScript · Bun · SolidJS / OpenTUI · Tailwind CSS · Drizzle ORM · Astro docs |

---

<p><code>06 / REPOSITORIES</code></p>

## Featured repositories

| Repository | Stack | What it is |
| --- | --- | --- |
| [openwriter](https://github.com/rumeshprasanga66-boop/openwriter) | TypeScript · Bun · SolidJS | [OpenWriter rebrand PR #1](https://github.com/rumeshprasanga66-boop/openwriter/pull/1) — the open source AI writing agent *(in progress)* |
| [ADHDD-DASHBOARD](https://github.com/rumeshprasanga66-boop/ADHDD-DASHBOARD) | Next.js · TypeScript · Prisma | ADHD-friendly personal dashboard for budgets, routines, appointments, food and workouts |
| [clean-code-ai](https://github.com/rumeshprasanga66-boop/clean-code-ai) | Next.js · Tailwind · shadcn/ui · Prisma | AI code-quality SaaS landing page with a complete auth flow |
| [coding-agent-template](https://github.com/rumeshprasanga66-boop/coding-agent-template) | TypeScript · AI agents | Setup for Claude Code, Codex, Copilot, Cursor, Gemini CLI and opencode |
| [awesome-rumesh-ai](https://github.com/rumeshprasanga66-boop/awesome-rumesh-ai) | Curated list | Index of open-source AI agents, LLM tools and full-stack starters |
| [fastapi-nextjs-ai-fullstack](https://github.com/rumeshprasanga66-boop/fastapi-nextjs-ai-fullstack) | FastAPI · Next.js · PostgreSQL | Full-stack AI starter with Redis, JWT auth, Celery, Stripe and pydantic_ai |
| [portfolio](https://github.com/rumeshprasanga66-boop/portfolio) | Next.js · TypeScript · Framer Motion | Minimal developer portfolio built with Tailwind CSS and Prisma |
| [ai-prompt-portfolio](https://github.com/rumeshprasanga66-boop/ai-prompt-portfolio) | HTML · CSS · JavaScript | Static site about prompt engineering and practical AI prompts |
| [freecodecamp-back-end-development-and-apis](https://github.com/rumeshprasanga66-boop/freecodecamp-back-end-development-and-apis) | Node.js · Express · MongoDB | All five freeCodeCamp Back End Development and APIs certification projects with automated user-story tests |

More experiments, starter templates and notes in [all repositories](https://github.com/rumeshprasanga66-boop?tab=repositories).

---

<p><code>07 / CONTRIBUTIONS</code></p>

## Open-source contributions

Small, real upstream improvements — documentation fixes, bug fixes and integrations. All pull requests below are **open** and awaiting review or merge.

| PR | Type | Summary |
| --- | --- | --- |
| [t3-oss/create-t3-app#2260](https://github.com/t3-oss/create-t3-app/pull/2260) | `docs` | Replace broken Stripe tutorial link in FAQ across EN/PT/RU/UK docs |
| [chatwoot/chatwoot#15620](https://github.com/chatwoot/chatwoot/pull/15620) | `feat(integrations)` | Add Notion and Todoist conversation hooks |
| [rumeshprasanga66-boop/openwriter#1](https://github.com/rumeshprasanga66-boop/openwriter/pull/1) | `feat` | Rebrand website and copy as OpenWriter |

See [all pull requests](https://github.com/search?q=author%3Arumeshprasanga66-boop+type%3Apr&type=pullrequests).

> Upstream projects I fork and learn from: [create-t3-app](https://github.com/t3-oss/create-t3-app), [mem0](https://github.com/mem0ai/mem0), [openai-agents-python](https://github.com/openai/openai-agents-python), [OpenShorts](https://github.com/mutonby/openshorts), [ComfyUI](https://github.com/comfyanonymous/ComfyUI), [Payload](https://github.com/payloadcms/payload). I don't claim authorship of upstream code.

---

<p><code>08 / ACTIVITY</code></p>

## GitHub activity

```text
$ activity --recent --author rumeshprasanga66-boop
2026-12-24  OPEN PR  rumeshprasanga66-boop/openwriter#1   feat: rebrand website as OpenWriter
2026-11-26  OPEN PR  t3-oss/create-t3-app#2260             docs: replace broken Stripe tutorial link in FAQ
2026-08-30  OPEN PR  chatwoot/chatwoot#15620               feat(integrations): Notion + Todoist hooks
```

Live activity lives on GitHub — no static counters here:

[Contribution graph](https://github.com/rumeshprasanga66-boop) · [Public activity](https://github.com/rumeshprasanga66-boop?tab=overview) · [Pull requests](https://github.com/search?q=author%3Arumeshprasanga66-boop+type%3Apr&type=pullrequests) · [Substack notes](https://rumesh.substack.com/)

---

<p><code>09 / CONTACT</code></p>

## Contact

Open to work and open-source collaborations on AI agents, writing tools, and full-stack web products.

| Channel | Link |
| --- | --- |
| **Email** | [rumeshprasanga66@gmail.com](mailto:rumeshprasanga66@gmail.com) |
| **GitHub** | [@rumeshprasanga66-boop](https://github.com/rumeshprasanga66-boop) |
| **Portfolio** | [rumeshprasanga66-boop.github.io/portfolio](https://rumeshprasanga66-boop.github.io/portfolio/) |
| **Writing** | [rumesh.substack.com](https://rumesh.substack.com/) |
| **ORCID** | [0009-0009-4662-5595](https://orcid.org/0009-0009-4662-5595) |

[Email](mailto:rumeshprasanga66@gmail.com) · [GitHub](https://github.com/rumeshprasanga66-boop) · [Portfolio](https://rumeshprasanga66-boop.github.io/portfolio/) · [Substack](https://rumesh.substack.com/) · [ORCID](https://orcid.org/0009-0009-4662-5595)

---

<div align="center">
  <img src="https://raw.githubusercontent.com/rumeshprasanga66-boop/rumeshprasanga66-boop/main/assets/divider.svg" width="420" alt="" />
  <br />
  <a href="https://github.com/rumeshprasanga66-boop/openwriter/pull/1">
    <img src="https://raw.githubusercontent.com/rumeshprasanga66-boop/rumeshprasanga66-boop/main/assets/logo.png" width="40" alt="OpenWriter logo" />
  </a>
  <br />
  <sub>[ OPENWRITER · RUMESH PRASANGA ] — Built in the open, for the open web.</sub>
</div>
