# Multi-Agent Blog Writing System (LangGraph)

A multi-agent pipeline that plans, optionally researches, and writes full technical blog posts — including automatically deciding where diagrams would help and generating them.

## Architecture

```
Router → (Research, if needed) → Orchestrator → Workers (parallel) → Reducer (merge → decide images → generate images)
```

Built as a single LangGraph `StateGraph`, with the reducer stage itself implemented as a nested subgraph.

## How each stage works

### 1. Router
An LLM call (structured output via a `RouterDecision` schema) decides, before any planning happens, whether the topic needs external research at all:
- **`closed_book`** — evergreen concepts, no research needed
- **`hybrid`** — evergreen content that needs a few up-to-date examples/tools
- **`open_book`** — genuinely time-sensitive (news, "latest," pricing, policy)

The mode also sets a `recency_days` window used later to filter evidence (7 days for open_book, 45 for hybrid, ~10 years for closed_book).

### 2. Research (conditional)
If research is needed, the graph routes to a research node that runs Tavily searches for each query the router generated, then uses a second structured-output LLM call to turn raw search results into a deduplicated (by URL) list of `EvidenceItem`s — with a rule to never guess a publish date it isn't confident about. For `open_book` topics, evidence outside the recency window is filtered out entirely before it ever reaches the writer.

### 3. Orchestrator
Takes the topic (and evidence, if any) and produces a structured `Plan`: a blog title, audience, tone, a `blog_kind` (explainer / tutorial / news_roundup / comparison / system_design), and 5–9 `Task` objects — each with its own goal, 3–6 bullet points, a target word count, and flags for whether that specific section requires research, citations, or code.

### 4. Fan-out to parallel workers
This is the core "multi-agent" part: instead of one LLM writing the whole post top-to-bottom, `fanout()` uses LangGraph's `Send` API to dispatch **one worker invocation per task, in parallel**, each with only the context it needs (its own task, the shared plan, and the evidence pool). Workers write independently and their `(task_id, section_md)` results are collected back into the shared state via an `operator.add`-annotated list.

Each worker enforces its own constraints: for `open_book` content, it's instructed to attach a source link for every specific claim or explicitly say "Not found in provided sources" rather than invent one; for `requires_code` tasks, it must include a working snippet.

### 5. Reducer (subgraph): merge → decide images → generate images
A separate nested `StateGraph` handles assembly:
- **`merge_content`** — sorts sections back into their original task order and joins them under the blog title
- **`decide_images`** — a structured-output call that decides if the post needs diagrams (max 3), inserting placeholders like `[[IMAGE_1]]` directly into the markdown, each with its own generation prompt, alt text, and caption
- **`generate_and_place_images`** — calls Gemini (`gemini-2.5-flash-image`) to generate each image, saves it under `images/`, and replaces the placeholder with a proper markdown image + caption. If generation fails, it degrades gracefully — the placeholder is replaced with a visible "[IMAGE GENERATION FAILED]" block containing the original prompt, instead of silently breaking the document.

## What was hardest to get right

Getting the orchestrator to produce **independent** tasks — ones a worker can write in isolation without needing another section's output — took the most iteration. If tasks overlap or depend on each other, parallel workers either repeat content or contradict each other, since none of them see what the others are writing.

## Tools

Python, LangGraph (`StateGraph`, `Send`, conditional edges, subgraphs), LangChain, OpenAI (`gpt-4.1-mini`), Pydantic (structured schemas for every stage — `RouterDecision`, `EvidencePack`, `Plan`, `Task`, `GlobalImagePlan`, `ImageSpec`), Tavily Search, Google Gemini (image generation)

## What I'd build next

- A critique/revision loop: let the reducer flag a weak section and send it back to its worker instead of accepting every section as final
- Retry logic around the Tavily research call (currently returns an empty evidence list on any exception, which silently degrades an open_book post to unsupported claims)
- Streaming section-by-section output instead of waiting for the full graph to complete
