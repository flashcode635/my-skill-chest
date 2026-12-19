---
name: research
description: Conduct structured, cited deep research and deliver a final text-only PDF report. Use for academic surveys, technology comparisons, market research, due diligence, literature reviews, or multi-source investigations. Produces an outline, field definitions, validated JSON findings, Markdown, and a PDF.
metadata:
  version: "1"
---

# Deep Research

Use this skill when the user asks for comprehensive, evidence-based research on a topic.
The final deliverable MUST be a text-only PDF in the requested topic directory. Also retain Markdown
and JSON outputs for auditability.

## Workflow

### 1. Clarify scope

Ask the user only when necessary:
- Research topic and intended audience
- Time range, geography, or document type
- Preferred output language
- Any items or sources that must be included or excluded

Do not block for details the topic clearly defines.

### 2. Build the research design

From existing knowledge, create:
- A concise research question
- A list of research items or entities
- Field categories and fields to collect
- A coverage plan for authoritative, primary, and independent sources

Create `<topic-slug>/outline.yaml` and `<topic-slug>/fields.yaml`.

Outline format:

```yaml
topic: "Research topic"
research_question: "Specific question"
time_range: "All available or user-selected range"
items:
  - name: "Item name"
    category: "Optional category"
    description: "Why it matters"
execution:
  batch_size: 4
  output_dir: "./results"
  pdf_output: "./report.pdf"
```

Fields format:

```yaml
fields:
  Basic Information:
    - name: summary
      description: "Concise overview"
      detail_level: moderate
    - name: sources
      description: "Authoritative source links"
      detail_level: detailed
uncertain: []
```

Show the outline and fields for confirmation before expensive research.

### 3. Supplement with current sources

Search the web for missing items and fields. Prefer official publications, primary documentation,
peer-reviewed papers, regulatory filings, first-party datasets, and reputable secondary sources.
For every important claim, retain:
- A direct URL
- Source title or publisher
- Publication or access date
- Confidence level

Search at least one independent source for contentious or high-impact facts. Clearly mark unresolved
conflicts instead of guessing.

### 4. Conduct item research

For each item, produce JSON in `<topic-slug>/results/<item-slug>.json`.

Each JSON result should cover the fields from `fields.yaml`, use English field values unless the user
requested another language, and include:

```json
{
  "name": "Item name",
  "summary": "...",
  "sources": ["https://example.com/source"],
  "uncertain": []
}
```

Rules:
- Put uncertain values in `[uncertain]` strings.
- List field names that remain uncertain in `uncertain`.
- Never invent citations or quotes.
- Record conflicts and limitations in the relevant fields.

Process in controlled batches. Resume by skipping JSON files that already exist and pass validation.

### 5. Validate coverage
Check every JSON result against `fields.yaml` yourself:
- Required fields must be present.
- Nested fields must be covered.
- Invalid JSON must be corrected.
- `[uncertain]` values and stale sources must be reviewed.

Resolve missing required fields before finalizing.
Do not present a result as complete if validation failed.

### 6. Write the Markdown report

Create `<topic-slug>/report.md` containing:
- Title and research scope
- Executive summary
- Key findings
- Methodology and source criteria
- Table of contents
- Detailed findings by item
- Comparisons or tables where useful
- Uncertainty and conflicts
- Limitations
- Sources and bibliography

Skip `[uncertain]` values and fields listed in `uncertain` from definitive report conclusions.

### 7. Generate the PDF — mandatory

The PDF MUST contain text only. Do not include images, charts, diagrams, screenshots, logos, icons,
or custom visual graphics. Tables are allowed only when converted into plain text or simple text
rows; do not embed them as rendered image objects.

Convert the completed Markdown report to PDF using only the agent's normal document or file-writing
capabilities and any PDF mechanism already available in the host. Do not install or add a separate
research tool or PDF tool for this skill.

Before finishing:
- Verify that `<topic-slug>/report.pdf` exists.
- Use `pdfinfo` if available, or read the first bytes and run a non-zero-size check.
- Report the PDF path as the primary deliverable.
- Retain `report.md` and `results/` as supporting artifacts.

Do not finish with only a Markdown or JSON report.

## Quality bar

- Cite claims with source links.
- Distinguish fact, analysis, inference, and uncertainty.
- Prefer primary sources and recent evidence.
- Include a date stamp and time range.
- Avoid filler, unsupported rankings, and invented consensus.
- Check that every table and item in the PDF is readable.
