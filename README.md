# Context Engine: Markdown + YAML Frontmatter for AI Agents

**Use frontmatter as a semantic index. Load the body on demand. Let the agent write back.**

Files are your only source of truth. But indexing documents is expensive and ineffective. In [PATTERN.md](PATTERN.md) I propose a clean solution combining two things the agent world already knows well: Markdown + YAML frontmatter + RAG tools. Memory is the environment and nothing else.

## How it works

Every document has a YAML frontmatter block with typed, queryable fields — status, priority, owner, dates, summary. The agent never reads full documents upfront. Instead:

1. **Query metadata** — filter or search over frontmatter only
2. **Pick candidates** — select the few documents that actually matter
3. **Load the body** — read full Markdown only for those candidates
4. **Act** — reason with the complete content
5. **Write back** — update or create Markdown files, not just chat responses

Context cost grows with the number of questions, not the size of the workspace.

## What a document looks like

```yaml
---
document_type: incident
incident_id: INC-2026-0042
service: payments-api
severity: critical
status: mitigated
customer_tier: enterprise
owners:
  - sre
  - backend
opened_at: 2026-03-28T10:14:00
summary: Intermittent failure in payment authorization.
---
```

The YAML is indexed. The body below it — timeline, notes, analysis — is loaded only when this document is selected as relevant.

## Read the full pattern

**[PATTERN.md →](PATTERN.md)** — thesis, principles, Python data models, tool contracts, trade-offs, and anti-patterns.

## License

MIT
