# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

This repo is **multi-context**: each system has its own vocabulary.

| Context | Code | Glossary | ADRs |
| --- | --- | --- | --- |
| System A: political knowledge graph | `backend/polgraph/` | `backend/polgraph/GLOSSARY.md` | `backend/polgraph/docs/adr/` |
| System B: social claims capture | `backend/socialclaims/` | `backend/socialclaims/GLOSSARY.md` | `backend/socialclaims/docs/adr/` |
| System C: evidence graph | `backend/evidencegraph/` | `backend/evidencegraph/GLOSSARY.md` | `backend/evidencegraph/docs/adr/` |

Decisions that span systems (e.g. the System A → B bundle contract) go in the root `docs/adr/`.

## Before exploring, read these

- **`GLOSSARY-MAP.md`** at the repo root: it points at one `GLOSSARY.md` per context. Read each one relevant to the topic.
- **`docs/adr/`**: read system-wide ADRs that touch the area you're about to work in, and also check `backend/<context>/docs/adr/` for context-scoped decisions.
- **`AGENTS.md`**: the constitution-first protocol for System A's country structures; it overrides any glossary or ADR on that topic.

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) creates them lazily when terms or decisions actually get resolved.

## File structure

```
/
├── GLOSSARY-MAP.md                ← points to each context's glossary
├── docs/adr/                      ← system-wide decisions
└── backend/
    ├── polgraph/
    │   ├── GLOSSARY.md
    │   └── docs/adr/              ← System A decisions
    ├── socialclaims/
    │   ├── GLOSSARY.md
    │   └── docs/adr/              ← System B decisions
    └── evidencegraph/
        ├── GLOSSARY.md
        └── docs/adr/              ← System C decisions
```

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in the relevant `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (bundle hash scope), but worth reopening because…_
