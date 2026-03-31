# Context Engine: Markdown + YAML Frontmatter for AI Agents

## Use frontmatter as a semantic index. Load the body on demand. Let the agent write back.

## What this is

This pattern treats Markdown documents as the primary unit of context for an agent.
Each file serves two distinct roles:

- the YAML frontmatter carries semantic meaning and business logic
- the Markdown body carries narrative, human detail, and material that only needs to be read on demand

The core idea is to separate what needs to be indexed and queried frequently from what only needs to be read in full when it actually becomes relevant context.

This produces a context engine that is cheap, auditable, human-editable, and natural for agents.

## Thesis and principles

We don't index the full body of files by default.
We index only the YAML.

The agent discovers which documents matter through:

- deterministic filters over metadata
- lexical search over serialized metadata
- RAG over serialized metadata

After that, the agent calls `load_document` to read the full Markdown only for documents that passed the funnel.

The right flow is:

1. query metadata
2. pick a few candidates
3. load the full body only for those candidates
4. act
5. respond by writing back to Markdown

A few practical rules that support this:

- The Markdown file is the unit of persistence.
- YAML frontmatter is the query interface.
- The index is born from the YAML, not the body.
- The agent queries before it reads.
- The agent writes to files, not just to chat.
- Chat becomes a coordination envelope, not the source of truth.

## Why this works

YAML acts as a semantic interface between human, system, and agent.

It concentrates the fields that actually matter for decisions:

- document type
- state
- priority
- categories
- owners
- dates
- scope keys
- short summary
- any other business attribute with a known shape

The Markdown body remains the place for:

- long-form analysis
- history
- free-form observations
- justifications
- detailed checklists
- human context that would be too expensive to index in full

This avoids two common mistakes:

- using embeddings on too much text and paying a lot to discover very little
- reducing everything to tables and losing the natural expressiveness of Markdown

## Document structure

A typical document looks like this:

```md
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
tags:
  - outage
  - api
opened_at: 2026-03-28T10:14:00
updated_at: 2026-03-28T11:02:00
summary: Intermittent failure in payment authorization.
---

# Incident INC-2026-0042

## Symptoms

Authorization requests returned 502 errors in short bursts.

## Timeline

- 10:14 UTC: alert fired
- 10:19 UTC: rollback initiated
- 10:31 UTC: error rate returned to normal

## Notes

Main hypothesis: regression in the token cache layer.
```

The system indexes the YAML block above.
The body only enters context when `load_document("incidents/INC-2026-0042.md")` is called.

## Frontmatter is not decorative metadata

Here the YAML doesn't just serve as tags or a title.
It expresses business rules the engine can operate on.

Examples of useful attributes:

- `status`
- `priority`
- `risk_level`
- `stage`
- `owner_team`
- `review_due_at`
- `region`
- `product_line`
- `compliance_scope`

When these fields are strongly typed, the context engine can answer questions without reading the full body:

- "which cases are blocked?"
- "which documents are due this week?"
- "which enterprise tickets haven't been reviewed yet?"
- "which critical incidents for service X are still open?"

## Example in another domain: editorial pipeline

```md
---
document_type: article
article_id: ART-2026-118
publication: fintech-weekly
status: review
section: regulation
audience: executives
editor: marina
review_due_at: 2026-04-03
seo_keyword: open banking brazil
summary: Executive analysis of the impact of the new open banking phase.
---

# Open Banking: what changes for executives

## Draft

Main article text...
```

With this, the agent can quickly discover:

- articles in review
- articles due today
- articles in a specific section
- articles for a specific audience

Without loading all the drafts.

## Data model in Python

The YAML shape should be explicit.
Don't use raw `dict` when the document has a known contract.

```python
from datetime import date, datetime
from typing import Literal

from pydantic import BaseModel, Field


class EditorialFrontmatter(BaseModel):
    article_id: str = Field(min_length=1, max_length=40)
    document_type: Literal["article"] = Field(description="Stable type discriminator")
    publication: str = Field(min_length=1, max_length=120)
    status: Literal["draft", "review", "scheduled", "published"] = Field(description="Current editorial state")
    section: str = Field(min_length=1, max_length=80)
    audience: Literal["consumer", "operator", "executive"] = Field(description="Primary audience")
    editor: str = Field(min_length=1, max_length=120)
    review_due_at: date | None = Field(default=None, description="Review deadline")
    updated_at: datetime = Field(description="Last material update")
    summary: str = Field(min_length=1, max_length=300, description="Short summary for indexing")


class ParsedMarkdownDocument(BaseModel):
    path: str = Field(description="Relative file path")
    metadata: EditorialFrontmatter = Field(description="Validated frontmatter")
    body: str = Field(description="Plain Markdown without frontmatter")
```

## Parsing and serialization

```python
import yaml


def parse_markdown_document(*, path: str, file_text: str) -> ParsedMarkdownDocument:
    if not file_text.strip().startswith("---"):
        raise ValueError(f"Document missing YAML frontmatter: path={path}")

    lines = file_text.splitlines()
    if len(lines) < 3 or lines[0].strip() != "---":
        raise ValueError(f"Invalid frontmatter: path={path}")

    end_index = None
    for index in range(1, len(lines)):
        if lines[index].strip() == "---":
            end_index = index
            break

    if end_index is None:
        raise ValueError(f"Unclosed frontmatter block: path={path}")

    yaml_block = "\n".join(lines[1:end_index])
    body = "\n".join(lines[end_index + 1 :]).strip()
    raw_metadata = yaml.safe_load(yaml_block)
    if not isinstance(raw_metadata, dict):
        raise ValueError(f"Frontmatter must be a YAML mapping: path={path}")

    metadata = EditorialFrontmatter.model_validate(raw_metadata)
    return ParsedMarkdownDocument(path=path, metadata=metadata, body=body)


def render_markdown_document(document: ParsedMarkdownDocument) -> str:
    metadata_yaml = yaml.safe_dump(
        document.metadata.model_dump(mode="json"),
        sort_keys=False,
        allow_unicode=False,
    ).rstrip()
    return f"---\n{metadata_yaml}\n---\n\n{document.body}"
```

## How the index is built

The index doesn't need to know the body.
It only needs the queryable representation of the YAML.

```python
def build_index_text(document: ParsedMarkdownDocument) -> str:
    metadata = document.metadata
    lines = [
        f"document_type: {metadata.document_type}",
        f"article_id: {metadata.article_id}",
        f"publication: {metadata.publication}",
        f"status: {metadata.status}",
        f"section: {metadata.section}",
        f"audience: {metadata.audience}",
        f"editor: {metadata.editor}",
        f"review_due_at: {metadata.review_due_at.isoformat() if metadata.review_due_at else ''}",
        f"updated_at: {metadata.updated_at.isoformat()}",
        f"summary: {metadata.summary}",
    ]
    return "\n".join(lines)
```

This text can go into:

- SQLite + FTS
- BM25
- embeddings
- vector store
- any combination of the above

But the source of the index remains the YAML.

## Minimal tools

An agent that works well with this pattern needs few tools, but with clear contracts.

### 1. `filter_documents`

Deterministic query over metadata.

```python
from datetime import date
from typing import Literal

from pydantic import BaseModel, Field


DocumentType = Literal["article", "incident", "contract", "policy"]


class DocumentListItem(BaseModel):
    path: str = Field(description="Relative document path")
    document_type: DocumentType = Field(description="Document type")
    title: str = Field(description="Human-readable title")
    summary: str = Field(description="Short summary")
    status: str | None = Field(default=None, description="Primary state")
    updated_at: date | None = Field(default=None, description="Primary date for sorting")


def filter_documents(
    *,
    document_types: tuple[DocumentType, ...] = (),
    status: tuple[str, ...] = (),
    owner: str | None = None,
    due_before: date | None = None,
    max_documents: int = 20,
) -> tuple[DocumentListItem, ...]:
    ...
```

Use when the question is already structured.

### 2. `search_documents`

Semantic or lexical search over the indexed YAML text.

```python
class DocumentSearchHit(BaseModel):
    score: float = Field(description="Search relevance")
    item: DocumentListItem = Field(description="Matched document")


def search_documents(
    *,
    query: str,
    document_types: tuple[DocumentType, ...] = (),
    limit: int = 5,
) -> tuple[DocumentSearchHit, ...]:
    ...
```

Use when the question is open, vague, or narrative.

### 3. `load_document`

Loads the full body only after selection.

```python
class LoadedDocument(BaseModel):
    path: str = Field(description="Relative document path")
    document_type: DocumentType = Field(description="Document type")
    title: str = Field(description="Title")
    summary: str = Field(description="Summary")
    content: str = Field(description="Full Markdown content")
    read_token: str = Field(description="Hash of the version read")


def load_document(path: str, *, max_content_chars: int = 12000) -> LoadedDocument:
    ...
```

### 4. `write_document` or `update_document`

The agent should be able to write back to the document system.

```python
class WriteDocumentRequest(BaseModel):
    path: str = Field(description="Target document")
    new_content: str = Field(description="Complete Markdown content ready to write")
    expected_read_token: str = Field(description="Token from last read to prevent stale writes")


def write_document(request: WriteDocumentRequest) -> None:
    ...
```

`expected_read_token` matters because it prevents the agent from overwriting a file that changed after `load_document`.

## RAG and logical queries coexist well

This pattern does not choose between RAG and deterministic queries.
It uses both in the right place.

Use logical queries when:

- the filter is well-defined
- the fields are already in the YAML
- the question demands precision
- cardinality needs to be controlled

Use RAG over YAML when:

- the question came in natural language
- the user described a case, not a filter
- the agent wants to recall "which document seems related"

RAG here does not replace the schema.
It is a discovery mechanism on top of the schema.

## Agent operational flow

The expected agent behavior looks roughly like this:

```text
1. Receive a question
2. Decide whether the question is structured or open
3. Use filter_documents or search_documents
4. Select a few candidates
5. Call load_document on the strong candidates
6. Reason with the full body
7. Update or create Markdown documents
8. Respond in chat with a short summary of what changed
```

This flow is better than loading everything into the prompt because cost grows with the number of questions, not the total size of the workspace.

## Directing the agent to write back to files

If the workspace is going to function as real operational memory, the agent needs to be instructed to record conclusions in documents — not just reply in chat.

The system instructions that matter:

- When producing durable analysis, write it to the right Markdown document instead of leaving it only in the chat response.
- Use chat to summarize the action taken and point to the file that changed.

In practice, the agent starts doing things like:

- updating an incident with a new timeline entry
- appending a decision to a contract
- creating a review summary in an editorial draft
- recording a conclusion in a policy document

Chat becomes the notification.
Markdown becomes the memory.

## Example tool loop in Python

```python
def answer_user_question(user_text: str) -> str:
    # In practice, the decision between filter and search is made by the LLM
    # based on the intent of the question — not by keyword matching.
    # This example uses a naive heuristic just to illustrate the flow.

    if "due" in user_text or "overdue" in user_text:
        candidates = filter_documents(
            document_types=("article",),
            status=("review", "draft"),
            max_documents=10,
        )
    else:
        hits = search_documents(query=user_text, document_types=("article", "policy"), limit=3)
        candidates = tuple(hit.item for hit in hits)

    loaded_documents = []
    for candidate in candidates[:3]:
        loaded_documents.append(load_document(candidate.path))

    answer_markdown = build_answer_markdown(user_text=user_text, documents=tuple(loaded_documents))
    target_path = decide_target_document(user_text=user_text, documents=tuple(loaded_documents))
    latest_document = load_document(target_path)
    write_document(
        WriteDocumentRequest(
            path=target_path,
            new_content=merge_answer_into_document(
                current_markdown=latest_document.content,
                answer_markdown=answer_markdown,
            ),
            expected_read_token=latest_document.read_token,
        )
    )
    return f"Updated {target_path} with the requested analysis."
```

## Advantages

- Context cost drops significantly.
- The schema is explicit.
- Users can edit and audit everything in plain text.
- The agent stops depending on a monolithic prompt.
- The system is greppable.
- RAG operates over small, stable material.
- The detailed body remains available when needed.

## Trade-offs

- Frontmatter must be taken seriously. Documents without schema degrade the engine.
- Writing good schemas takes effort.
- Read and write tools need to be safe.
- The agent needs to be instructed to query before asserting.
- `write_document` with full rewrite is the simplest contract, but it doesn't have to be the only write operation. In a real implementation, separating metadata updates, body appends, and batch updates can significantly reduce write cost without complicating the mental model.
- The frontmatter schema will change. New fields appear, old fields lose relevance. The engine needs a strategy for this — even a simple one, like defaults for missing fields and tolerant validation on pre-existing documents. Schemas that break on the first evolution kill adoption.

## Anti-patterns

- Stuffing the full body of every document into the base prompt.
- Treating frontmatter as an unvalidated `dict` bag.
- Relying only on vector search without deterministic filters.
- Leaving chat as the only place decisions are recorded.
- Allowing writes without a freshness check.
- Mixing business fields with temporary operational junk in the YAML.

## When to use

This pattern works very well when:

- there are many human-editable documents
- the agent needs to discover context dynamically
- the domain has queryable states and attributes
- memory needs to remain readable outside the agent
- context cost matters

It is not the best choice when:

- the domain is too small to justify a schema
- everything changes every second and almost nothing deserves document persistence
- the full body always needs to be read regardless

## Rule of thumb

If an attribute changes the agent's behavior, it probably belongs in the frontmatter.
If a piece of text exists for detailed human reading, it probably belongs in the Markdown body.

The context engine is born exactly from this division.
