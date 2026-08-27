# OpenAI / ChatGPT / Codex / AAPI Usage

This repository is compatible with Agent Skills that use a root `SKILL.md` plus supporting `references/` files.

## Recommended use in AAPI

Treat the repository as a reusable skill package rather than copying its SEO logic into AAPI Core.

```text
AAPI
  ↓
Skill Registry / External Skill Adapter
  ↓
fire-your-seo-agency
  ↓
Diagnose → Implement → Verify → Measure
```

### Reuse-First integration rule

- Do not move SEO/AEO/GEO/LLMO/NEO logic into AAPI Core.
- Keep this repository independently versioned.
- Bind a specific immutable commit when AAPI records execution evidence.
- Give the skill only the tools it needs for the active task.
- Web inspection is read-only by default; repository edits require explicit writable repository context.
- Account-bound actions such as Search Console or Naver Search Advisor registration remain user-authorized operations.

## Install as a local Agent Skill

Clone this repository into the skill directory supported by the OpenAI/Codex environment you use, preserving this layout:

```text
fire-your-seo-agency/
├─ SKILL.md
└─ references/
   ├─ seo.md
   ├─ aeo.md
   ├─ geo.md
   ├─ llmo.md
   ├─ neo-naver.md
   └─ measure.md
```

The exact skill directory can vary by product/runtime. The important contract is that `SKILL.md` stays at the skill root and the relative `references/...` paths remain intact.

## Invocation examples

Natural-language invocation is preferred:

```text
Use fire-your-seo-agency to audit https://example.com.
```

```text
Use fire-your-seo-agency to inspect this repository and implement only the highest-priority technical SEO fixes, then verify them.
```

```text
Run the SEO/AEO/GEO/LLMO/NEO audit, but do not make changes. Return evidence and priorities only.
```

## Tool-neutral behavior

The skill must adapt to the runtime rather than assuming a specific vendor tool.

### Website access available

Inspect public pages, response HTML, robots.txt, sitemaps, structured data, status codes, canonical tags, and other observable evidence using the runtime's web/browser/network tools.

### Shell available

`curl` and similar commands may be used as reproducible crawler-eye checks.

### Repository/file access available

Inspect the existing implementation first. Reuse existing components before editing. Make the smallest change that satisfies the verified requirement.

### No write access

Do not pretend to have changed the site. Return file/path-level recommendations or a patch plan instead.

## Evidence contract for AAPI

AAPI should record at least:

```text
skill_name
skill_commit
input_target
execution_mode              # audit-only | implementation
observations
changes                     # empty for audit-only
verification_evidence
measurement_baseline
remeasurement_plan
result_status
```

Recommended result status:

```text
PASS
PARTIAL
INDETERMINATE
BLOCKED_USER_ACTION
```

A skill run is not `PASS` merely because files changed. Verification and a measurement plan are required.

## Security boundary

This skill never gains authority merely because it produced a recommendation.

```text
Skill Recommendation
      ≠
Execution Authority
      ≠
Account Authorization
```

For AAPI integration, preserve the same non-transitive authority boundary used elsewhere in the system: the skill may diagnose and propose; actual mutation must still be authorized by the surrounding runtime/policy context.
