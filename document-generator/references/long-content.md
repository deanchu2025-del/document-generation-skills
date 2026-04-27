# Long Content Generation Strategy

When a single chapter exceeds the model's output token limit, use chunked generation with context passing.

## When to Chunk

- Estimated chapter length > 4000 tokens (roughly 3000 Chinese characters)
- Chapter contains multiple complex sub-sections (e.g. 5+ sub-sections with tables)
- Chapter-level business skill defines 4+ sub-structure items

## Chunked Generation Flow

```
Chapter "业务架构" has sub-sections: [业务域划分, 核心业务流程, 业务流程图, 各域业务说明]

Chunk 1: Generate "业务域划分"
  → output content + summary_for_next
  → persist to notes/chapters/chapter-3-chunk-1.json

Chunk 2: Generate "核心业务流程"
  → input: summary_for_next from chunk 1
  → output content + summary_for_next
  → persist to notes/chapters/chapter-3-chunk-2.json

... (continue for each sub-section)

Final: Merge all chunks → chapter-3.json
```

## Summary-for-Next

Each chunk outputs a `summary_for_next` field (max 500 tokens) containing:
- Key decisions made in this chunk (e.g. "identified 4 business domains: procurement, sales, inventory, finance")
- Data points that subsequent chunks need to reference
- Naming conventions established

This is the ONLY context passed between chunks — the full content of previous chunks is NOT re-sent.

## Checkpoint Recovery

Each chunk is persisted immediately after generation. If generation is interrupted:

1. Scan `notes/chapters/chapter-N-chunk-*.json` to find last completed chunk
2. Read its `summary_for_next`
3. Resume from the next chunk

## Chunk-Level Review

Two options (decide based on chapter importance):

- **Post-merge review** (default): Generate all chunks → merge → review entire chapter once
- **Per-chunk review** (for critical chapters): Review each chunk immediately → fix before next chunk

Use per-chunk review when the chapter-level business skill has strict validation rules that compound (e.g. "all business domains must be referenced in subsequent sections").

## Assembly After Chunking

After all chunks are generated and merged into the chapter JSON:
1. The merged chapter enters the normal review flow (Phase 3, Step 5-6)
2. If review fails, identify which chunk(s) caused the issue
3. Regenerate only the affected chunk(s), not the entire chapter
4. Re-merge and re-review
