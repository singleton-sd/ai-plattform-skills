# Singleton SD — Skills

[![skills.sh](https://skills.sh/b/singleton-sd/ai-plattform-skills)](https://skills.sh/singleton-sd/ai-plattform-skills)

Platform-agnostic skill library for AI agents. Skills work with any LLM that can follow a markdown prompt — Claude, GPT, Gemini, or your own agents.

Part of the [`singleton-sd/ai-plattform`](https://gitlab.com/singleton-sd/ai-plattform) umbrella.

**Source of truth:** [GitLab](https://gitlab.com/singleton-sd/ai-plattform/skills). [GitHub](https://github.com/singleton-sd/ai-plattform-skills) is a **read-only** public mirror for skills.sh and Claude Code marketplace installs — never open GitHub PRs or push feature branches there; ship GitLab MRs only.

## Installing a skill

**GitLab (canonical):**

```bash
npx skills add https://gitlab.com/singleton-sd/ai-plattform/skills --all
npx skills add https://gitlab.com/singleton-sd/ai-plattform/skills --skill isolated-worktree
```

**GitHub mirror (skills.sh / Claude Code):**

```bash
npx skills add singleton-sd/ai-plattform-skills --all
claude plugin marketplace add singleton-sd/ai-plattform-skills
```

Canonical skills live at `<category>/<skill-name>/SKILL.md`. Claude and the Skills CLI discover them through `.claude-plugin/marketplace.json`. Adapter folders (`.agents/skills`, `.claude/skills`, `.cursor/skills`, `.github/skills`, `.kiro/skills`, plus global `~/.kiro/skills` and `~/.gemini/config/skills`) are generated locally by `npm run link:skills` and are not committed.

Ollama and similar local models have no skill folder — load a `SKILL.md` as a system prompt.

## Available skills

### Engineering
| Skill | Description |
|-------|-------------|
| [`engineering/address-change-request-review`](engineering/address-change-request-review/SKILL.md) | Triage PR/MR review feedback on GitHub or GitLab; fix or justify; reply in-thread |
| [`engineering/babysit-pr`](engineering/babysit-pr/SKILL.md) | Keep a PR/MR merge-ready: conflicts, CI, in-thread review replies; leave thread resolution to reviewer or bot unless repo policy says otherwise |
| [`engineering/backend`](engineering/backend/SKILL.md) | NestJS + SQL Server + Prisma backend guidelines |
| [`engineering/code-review`](engineering/code-review/SKILL.md) | Review code for quality, correctness, and security |
| [`engineering/fix-bugbot`](engineering/fix-bugbot/SKILL.md) | **Deprecated** — use address-change-request-review for bot findings |
| [`engineering/form-ux`](engineering/form-ux/SKILL.md) | Implement and audit forms against submission, validation-timing, character-limit, pre-fill, password, and formatting UX rules |
| [`engineering/forward-email`](engineering/forward-email/SKILL.md) | Provision and diagnose Forward Email domains, DNS, aliases, and tokens |
| [`engineering/postkit-contact-consumer`](engineering/postkit-contact-consumer/SKILL.md) | Onboard a PostKit marketing/contact consumer across App Config, platform CORS, and mail domain |
| [`engineering/frontend`](engineering/frontend/SKILL.md) | React/Next.js frontend guidelines |
| [`engineering/git-conventions`](engineering/git-conventions/SKILL.md) | Apply commit format, branch naming, and ticket linking conventions |
| [`engineering/implement-feature`](engineering/implement-feature/SKILL.md) | Implement an approved spec, verify locally, and submit a PR/MR |
| [`engineering/isolated-worktree`](engineering/isolated-worktree/SKILL.md) | Implement and review in a sibling git worktree from the latest default branch |
| [`engineering/pipelines-npm`](engineering/pipelines-npm/SKILL.md) | Include singletonsd/pipelines/npm GitLab CI and configure GitLab/npmjs publish |
| [`engineering/publish-npm-library`](engineering/publish-npm-library/SKILL.md) | Publish public `@singleton-sd` libraries to npmjs via OIDC and the singleton-release App |
| [`engineering/refactoring`](engineering/refactoring/SKILL.md) | Identify and apply targeted refactoring improvements |
| [`engineering/register-permissions`](engineering/register-permissions/SKILL.md) | Register OpenFGA / ReBAC permission catalog entries |
| [`engineering/repo-init`](engineering/repo-init/SKILL.md) | Initialize a repo with husky, commitlint, and release-it |
| [`engineering/repo-init-npm-publish`](engineering/repo-init-npm-publish/SKILL.md) | Scaffold publishable npm packages and CLI tools with GitLab, CI, and release setup |
| [`engineering/route53-subdomains`](engineering/route53-subdomains/SKILL.md) | Create/update/delete Route 53 DNS records for project subdomains using Key Vault agent credentials |
| [`engineering/schema-driven-forms`](engineering/schema-driven-forms/SKILL.md) | Build forms with Zod → JSON Schema → JSON Forms and token renderers |
| [`engineering/set-up-product-assets-repo`](engineering/set-up-product-assets-repo/SKILL.md) | Create a product assets repo: gh-pages catalog, immutable snapshots, App-token release |
| [`engineering/storybook`](engineering/storybook/SKILL.md) | Storybook stories and Chromatic snapshot workflow |
| [`engineering/submit-change-request`](engineering/submit-change-request/SKILL.md) | Push branch, open PR/MR on GitHub or GitLab, wait for CI, update ClickUp or repo issue |
| [`engineering/test-generation`](engineering/test-generation/SKILL.md) | Generate comprehensive, meaningful tests |

### Design
| Skill | Description |
|-------|-------------|
| [`design/claude-design-export`](design/claude-design-export/SKILL.md) | Export Claude Design `*.dc.html` folders to AI Markdown + PNG (pages, chrome, logos) |
| [`design/product-design`](design/product-design/SKILL.md) | Requirement → Google Stitch → approved Design Contract → ticket handoff |
| [`design/ux-critique`](design/ux-critique/SKILL.md) | Evaluate UI and user flows against usability heuristics |
| [`design/figma-token-review`](design/figma-token-review/SKILL.md) | Audit Figma design tokens for consistency and naming |

### Marketing
| Skill | Description |
|-------|-------------|
| [`marketing/blog-post-generator`](marketing/blog-post-generator/SKILL.md) | Draft structured, on-brand blog posts from a brief |
| [`marketing/seo-analysis`](marketing/seo-analysis/SKILL.md) | Analyze on-page SEO and provide prioritized recommendations |
| [`marketing/postiz-social-posting`](marketing/postiz-social-posting/SKILL.md) | Draft and schedule social posts through self-hosted Postiz (API/MCP), with the known MCP media-relay bug and direct-server workaround |

### Product
| Skill | Description |
|-------|-------------|
| [`product/prd-generator`](product/prd-generator/SKILL.md) | Generate a PRD from a feature idea or brief |
| [`product/refine-idea`](product/refine-idea/SKILL.md) | Shape a raw idea before requirements discovery |
| [`product/discover-requirements`](product/discover-requirements/SKILL.md) | Turn a refined idea into decision-complete requirements |
| [`product/discover-public-apis`](product/discover-public-apis/SKILL.md) | Brainstorm externally-enabled capabilities via public API catalogs |
| [`product/backlog-refinement`](product/backlog-refinement/SKILL.md) | Refine ideas into decision-complete work and route discovery, delivery, and human gates |
| [`product/idea-to-delivery`](product/idea-to-delivery/SKILL.md) | Turn a refined idea into an Epic, mergeable delivery slices, dependencies, and human gates |
| [`product/draft-technical-tickets`](product/draft-technical-tickets/SKILL.md) | Draft repo-reconciled parent/child host engineering issues for approval |

### Writing
| Skill | Description |
|-------|-------------|
| [`writing/summarization`](writing/summarization/SKILL.md) | Distill documents, threads, or transcripts into clear summaries |
| [`writing/translation`](writing/translation/SKILL.md) | Translate content while preserving tone and intent |
| [`writing/tone-adjustment`](writing/tone-adjustment/SKILL.md) | Rewrite content to match a target tone |
| [`writing/attention-friendly-response`](writing/attention-friendly-response/SKILL.md) | Opt-in answer-first, concise, scannable chat replies (presentation only) |

### Documents
| Skill | Description |
|-------|-------------|
| [`documents/pdf-content-renamer`](documents/pdf-content-renamer/SKILL.md) | Rename PDFs from document content with `YY-MM-DD` date-prefixed filenames via `@singleton-sd/ai-plattform-tools-pdf-context` |
| [`documents/pdf-to-markdown`](documents/pdf-to-markdown/SKILL.md) | Convert PDFs to audit-ready Markdown with `@opendataloader/pdf` (Node.js) for AI analysis |
| [`documents/pdf-shrink`](documents/pdf-shrink/SKILL.md) | Shrink PDFs locally from a file or folder with `minimal`/`optimal` presets via `@singleton-sd/ai-plattform-tools-pdf-shrink` |

### Compliance

Regulatory filing workflows — one folder per body (e.g. `compliance/asic`, `compliance/ato`).

| Skill | Description |
|-------|-------------|
| [`compliance/asic`](compliance/asic/SKILL.md) | Guide ASIC lodgements, archive receipt PDFs, and fill consent-form docx templates from OneDrive |

### Operations
| Skill | Description |
|-------|-------------|
| [`operations/task-management`](operations/task-management/SKILL.md) | Create and manage host issues and optional ClickUp product/tracking tickets |
| [`operations/task-driven-development`](operations/task-driven-development/SKILL.md) | Implement one host issue at a time with scoped staging and commit messages |
| [`operations/agent-orchestration`](operations/agent-orchestration/SKILL.md) | Coordinate multiple agents across issues and worktrees |
| [`operations/pr-agent-wake`](operations/pr-agent-wake/SKILL.md) | Fix an existing PR/MR after CI or review feedback (uses address-change-request-review) |
| [`operations/create-tracking-ticket`](operations/create-tracking-ticket/SKILL.md) | Create a ClickUp tracking ticket for ad-hoc work |
| [`operations/skill-authoring-workflow`](operations/skill-authoring-workflow/SKILL.md) | Create or update shared skills with task tracking and commit discipline |

## Tracker model

| System | Owns |
|--------|------|
| **ClickUp** | Product features + optional tracking tickets |
| **GitHub Issues** | Engineering work when the project is on GitHub |
| **GitLab Issues** | Engineering work when the project is on GitLab |

Profiles: [`config/tracker-profiles/`](config/tracker-profiles/README.md). Consumer repos set `.skills/profile` (`engineeringHost`: `github` | `gitlab`).

## AI product workflow

Composable path from idea to pull request. Skills stay single-purpose; orchestrators call them instead of copying logic.

```text
Feature idea (ClickUp or conversation)
      → refine-idea → discover-requirements
      → backlog-refinement / idea-to-delivery
      → draft-technical-tickets → GitHub or GitLab issues
      → task-driven-development / implement-feature
      → submit-change-request → PR/MR + CI wait
      → address-change-request-review (when feedback arrives)
```

Optional ClickUp product feature kept for visibility; engineering issue may include `Product feature: <ClickUp URL>` (read-only; no sync automation).

**Source of truth:** [GitLab](https://gitlab.com/singleton-sd/ai-plattform/skills). [GitHub](https://github.com/singleton-sd/ai-plattform-skills) is a read-only public mirror (no PRs).

### Future workflow compositions

Build these as thin orchestrators that call the stages above (and peers):

| Workflow | Typical stages |
|----------|----------------|
| `feature-from-idea` | product-design → draft-technical-tickets → implement-feature |
| `bug-fix` | diagnose → ticket (optional) → implement-feature |
| `api-first` | backend contract → draft-technical-tickets → implement-feature |
| `greenfield-module` | product-design → draft-technical-tickets → implement-feature |
| `landing-page` | product-design → draft-technical-tickets → implement-feature |
| `design-system-update` | product-design / figma-token-review → draft-technical-tickets → implement-feature |

### Future commands

```text
/design
/ticket
/implement
/implement codex
/implement cursor
/implement claude
```

## Skill format

Each skill lives in its own folder as a `SKILL.md` file:

```
<category>/
└── <skill-name>/
    └── SKILL.md
```

### SKILL.md frontmatter

```yaml
---
name: Skill Name
description: One-line description of what the skill does
tags: [category, action, domain]
audience: [engineers, product-managers, designers, marketers, all]
status: draft | stable | deprecated
---
```

### Skill body

Plain markdown instructions for the AI agent. Write as if briefing a smart colleague who has no prior context on the task.

## Adding a skill

1. Create a folder under the relevant category: `<category>/<skill-name>/`
2. Add a `SKILL.md` with the frontmatter above and instructions in the body
3. Add a row to the table in this README
4. Run `npm run link:skills` and commit the updated `.claude-plugin/` catalog
5. Open a GitLab merge request from a sibling worktree

If the skill doesn't fit an existing category, propose a new one in the MR description.

## Publishing to npm

```bash
npm publish
```

Requires: `npm login --scope=@singleton-sd`

## Resources

- [skills.sh](https://skills.sh/) — public skill registry
- [Skills CLI docs](https://skills.sh/docs) — `npx skills` usage
- [ai-plattform group](https://gitlab.com/singleton-sd/ai-plattform) — umbrella repository
