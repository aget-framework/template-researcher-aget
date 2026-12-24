# Template: Researcher Agent

> Synthesize knowledge through literature search and documented findings

**Version**: v3.40.2 | **Archetype**: Researcher | **Skills**: 41 installed; 29 required universal

---

## Why Researcher?

The Researcher archetype expands **knowledge through systematic inquiry**. Unlike casual information gathering, researcher agents provide:

- **Literature search** — Search across sources with structured queries and citation tracking
- **Documented findings** — Record discoveries with evidence, methodology, and implications
- **Knowledge synthesis** — Connect disparate information into coherent understanding

**For evaluators**: If you need an AI that can conduct methodical research and document findings for future reference, the Researcher archetype brings scholarly rigor to your knowledge work.

**Domain knowledge that compounds**: Researcher agents build persistent understanding of your research domain — prior findings, key sources, methodological preferences, and knowledge gaps. Unlike tools that start fresh each session, your agent accumulates research context that makes each literature search more targeted and each synthesis more connected.

---

## Skills

Researcher agents come with **2 archetype-specific skills** plus the universal AGET skills.

### Archetype Skills

| Skill | Description |
|-------|-------------|
| **aget-search-literature** | Search literature with structured queries. Tracks sources, extracts key findings, and maintains citation metadata. |
| **aget-document-finding** | Document research findings with evidence, methodology, and implications. Creates persistent, searchable records. |

### Universal Skills

All AGET agents include session management, knowledge capture, and health monitoring:

- `aget-wake-up` / `aget-wind-down` — Session lifecycle
- `aget-create-project` / `aget-review-project` — Project management
- `aget-record-lesson` / `aget-record-observation` — Learning capture
- `aget-check-health` / `aget-check-kb` / `aget-check-evolution` — Health monitoring
- `aget-propose-skill` / `aget-create-skill` — Skill development
- `aget-save-state` / `aget-file-issue` — State and issue management

---

## Ontology

Researcher agents use a **formal vocabulary** of 6 concepts organized into 2 clusters:

| Cluster | Concepts |
|---------|----------|
| **Research Process** | Query, Source, Finding |
| **Knowledge Artifacts** | Citation, Synthesis, Hypothesis |

This vocabulary enables precise communication about research activities.

See: [`ontology/ONTOLOGY_researcher.yaml`](ontology/ONTOLOGY_researcher.yaml)

---

## Quick Start

Once, a Python environment with the two packages the checks need:

```bash
python3 -m venv ~/.venvs/aget
source ~/.venvs/aget/bin/activate
python3 -m pip install pytest pyyaml
```

In every new terminal window, run the `source` line again first.

Fetch the template:

```bash
git clone https://github.com/aget-framework/template-researcher-aget.git my-researcher-agent
cd my-researcher-agent
```

In `.aget/version.json`, change `"agent_name"` to `"my-researcher-agent"` and keep every other line: the tests check them. Then test it:

```bash
python3 -m pytest tests/ -v
```

All tests should pass. Open your CLI agent from this same window and say "wake up".

### Try the Skills

In your CLI agent:

- `/aget-search-literature`: Search for information
- `/aget-document-finding`: Record a research finding

---

## What Makes Researcher Different

| Aspect | Casual Search | Researcher Agent |
|--------|---------------|------------------|
| **Search** | Ad-hoc queries | Structured literature review |
| **Sources** | Links forgotten | Citation tracking |
| **Findings** | Mental notes | Documented records |
| **Synthesis** | Implicit | Explicit knowledge connection |
| **Domain memory** | Starts fresh each session | Accumulates research expertise over time |

---

## .claude/ Directory

| Directory | Purpose | Owner |
|-----------|---------|-------|
| `.claude/skills/` | Slash command definitions | Framework + Agent |
| `.claude/agents/` | Subagent definitions | Agent |
| `.claude/rules/` | Path-scoped context rules | Agent |

Skills are provided by the template. Agents and rules directories are scaffolded for your customization.

---

## Framework Specification

| Attribute | Value |
|-----------|-------|
| **Framework** | [AGET v3.40.2](https://github.com/aget-framework/aget) |
| **Archetype** | Researcher |
| **Skills** | 41 installed (29 required universal + 12 additional); see `.claude/skills/` |
| **Ontology** | 6 concepts, 2 clusters |
| **License** | Apache 2.0 |

---

## Learn More

- **[AGET Framework](https://github.com/aget-framework/aget)** — Core framework documentation
- **[Archetype Guide](https://github.com/aget-framework/aget/blob/main/docs/GETTING_STARTED.md)** — All 12 archetypes explained
- **[Getting Started](https://github.com/aget-framework/aget/blob/main/docs/GETTING_STARTED.md)** — Full onboarding guide

---

## Related Archetypes

| Archetype | Best For |
|-----------|----------|
| **[Analyst](https://github.com/aget-framework/template-analyst-aget)** | Data analysis and metrics |
| **[Advisor](https://github.com/aget-framework/template-advisor-aget)** | Recommendations based on research |
| **[Spec-Engineer](https://github.com/aget-framework/template-spec-engineer-aget)** | Formalizing research into specs |

---

**AGET Framework** | Apache 2.0 | [Issues](https://github.com/aget-framework/aget/issues)

AGET version: 3.40.2
