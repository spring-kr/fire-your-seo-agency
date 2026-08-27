# 🔥 fire-your-seo-agency

[한국어](./README.ko.md) · **English**

![fire-your-seo-agency](./assets/social-preview.png)

> **Paying $400–$2,500/month for an SEO or "AI visibility" agency? Fire them. Your AI agent can do the work.**

A wave of services now charges monthly retainers for "AI-era search optimization",
"guaranteed ChatGPT citations", and "LLM visibility". Most of what they actually do is
**public standards and repeatable checklists**. When a human does it, it's a retainer.
When your agent does it, it's a skill.

This repository is a **`SKILL.md`-based Agent Skill**. It is designed to remain usable in
Claude Code, ChatGPT/Codex, and AAPI-style Agent Skill runtimes. The operating procedure is
tool-neutral: audit → implement when authorized → verify externally → measure.

## Built on real numbers

This is not theory. The same playbook, applied to [Chickenstock](https://www.chickstockfi.com) — a solo-built Korean stock research service:

- **1.54M search impressions in 30 days** (+85,578% MoM), 7.4K clicks
- Pages **cited paragraph-by-paragraph by Naver's AI Briefing**
- Zero ad spend — all inbound from search and AI citations

The journey is documented publicly on [Threads @kindainvestor](https://www.threads.com/@kindainvestor).

## The five lanes

| Lane | Target | The question it answers |
|---|---|---|
| **SEO** | Google & Bing crawlers | Can crawlers read and index my content? |
| **AEO** | Google AI Overviews, Bing Copilot | Does the answer engine cite me? |
| **GEO** | ChatGPT, Perplexity, Claude | When generative AI browses, am I a primary source? |
| **LLMO** | Model knowledge | Does the model know my brand accurately? |
| **NEO** | Naver search & AI Briefing | Can Naver read, index, and cite me? |

## Install

### Claude Code

```bash
# Project skill
git clone https://github.com/spring-kr/fire-your-seo-agency.git .claude/skills/fire-your-seo-agency

# Personal skill
git clone https://github.com/spring-kr/fire-your-seo-agency.git ~/.claude/skills/fire-your-seo-agency
```

Existing Claude-style invocation remains supported:

```text
/fire-your-seo-agency audit my site
```

### ChatGPT / Codex / OpenAI Agent Skill runtimes

Use the whole repository as one skill directory so the root `SKILL.md` and relative
`references/...` paths remain intact. The exact install directory depends on the runtime.

Natural-language examples:

```text
Use fire-your-seo-agency to audit https://example.com.
```

```text
Use fire-your-seo-agency on this repository. Implement only the highest-priority technical fixes and verify them externally.
```

### AAPI

Use this repository as an independently versioned external skill rather than copying its
SEO logic into AAPI Core.

```text
AAPI
  ↓
Skill Registry / External Skill Adapter
  ↓
fire-your-seo-agency
  ↓
Diagnose → Implement → Verify → Measure
```

Bind a specific `skill_commit` in AAPI evidence whenever possible. See
[`docs/OPENAI-CODEX-AAPI.md`](./docs/OPENAI-CODEX-AAPI.md) for the suggested authority and evidence contract.

## What it does

1. **Audit** — reads the site from a crawler-visible perspective and scores all five lanes
2. **Technical base** — fixes crawler visibility, sitemaps, metadata, canonical URLs, and structured data
3. **Intent landing pages** — designs pages around real user questions without spammy mass generation
4. **Machine readability** — llms.txt, JSON-LD, primary-source data, citation-ready structure
5. **Naver** — separates user-account operations from site-side implementation
6. **Verification** — checks externally observable results after code changes
7. **Measurement loop** — records a baseline and defines what to re-measure and when

## Runtime-neutral behavior

- If web access exists, inspect observable public evidence directly.
- If a shell exists, `curl` can be used as a reproducible crawler-eye check.
- If repository write access exists, inspect and reuse existing components before making the smallest justified change.
- If write access does not exist, never claim a change was made; return exact file/path-level guidance instead.
- Account-bound actions remain user-authorized operations.

## Authority boundary

```text
Skill Recommendation
      !=
Execution Authority
      !=
Account Authorization
```

A recommendation is not permission to mutate a repository, deploy a site, or act inside a user's external account.

## What it refuses to do

- ❌ Buying backlinks, engagement pods, content spam
- ❌ Guaranteed ranking/citation claims without measurement
- ❌ Keyword stuffing, hidden text, cloaking
- ❌ Pretending a change was made without write access

The philosophy remains: **AI citation starts with accurate, primary-source information, not tricks.**

## Structure

```text
SKILL.md               ← shared Agent Skill procedure
references/
  seo.md
  aeo.md
  geo.md
  llmo.md
  neo-naver.md
  measure.md
docs/
  OPENAI-CODEX-AAPI.md ← OpenAI/Codex/AAPI integration and evidence guidance
```

> Reference documents are currently written in Korean; the procedures and examples are still reusable by multilingual agents.

## License

MIT — use it freely, and keep the retainer money.
