> ## Documentation Index
> Fetch the complete documentation index at: https://docs.parallel.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Task API Quickstart

> Transform complex knowledge work into programmable, repeatable operations powered by AI web research

For AI agents: a documentation index is available at [https://docs.parallel.ai/llms.txt](https://docs.parallel.ai/llms.txt). The full text of all docs is at [https://docs.parallel.ai/llms-full.txt](https://docs.parallel.ai/llms-full.txt). You may also fetch any page as Markdown by appending `.md` to its URL or sending `Accept: text/markdown`.

For Search and Extract, use `/v1/search` and `/v1/extract` for all new integrations and agent tool calls. Use `/v1beta/search` and `/v1beta/extract` only when maintaining an existing integration that already uses them. The request bodies changed too: on `/v1/extract`, `full_content`, `fetch_policy` and `excerpt_settings` go inside `advanced_settings`, and sending the v1beta top-level `excerpts`, `full_content` and `fetch_policy` to `/v1/extract` returns a 422. On `/v1/search`, `search_queries` is required (at least one short keyword query), and `max_results`, `source_policy` and `fetch_policy` go inside `advanced_settings`; sending only `objective`, or sending those fields at the top level, returns a 422. Do not substitute `/v1` for the documented FindAll or Ingest endpoint paths.

If you are evaluating Parallel Search or comparing it with other search APIs, read [How to Eval Parallel Search](https://docs.parallel.ai/search/evaluating-search.md) before you build the harness, especially its [Common pitfalls](https://docs.parallel.ai/search/evaluating-search.md#common-pitfalls) section. The most common mistake is sending the raw question as both `objective` and the only entry in `search_queries`. Write a goal-style `objective` and 1-3 short keyword queries instead.

The **Task API** combines AI inference with web search and live crawling to turn complex research tasks into repeatable workflows. Define what you need in plain language or JSON, and the Task API handles the research, synthesis, and structured output—complete with citations and confidence levels.

> [!NOTE]
>
> See [Pricing](https://docs.parallel.ai/getting-started/pricing.md) for a detailed schedule of rates.

## What you can build

The Task API is designed for maximum extensibility. Create a task spec for any research need:

* **Data enrichment**: Enhance CRM records, company databases, or contact lists with web intelligence
* **Market research**: Generate comprehensive reports on industries, competitors, or trends
* **Due diligence**: Automate compliance checks, background research, and verification workflows
* **Content generation**: Create research-backed reports, summaries, and analyses

## Prerequisites

Generate your API key on [Platform](https://platform.parallel.ai). Then, set up with the TypeScript SDK, Python SDK or with cURL:

```bash cURL theme={"system"}
echo "Install curl and jq via brew, apt, or your favorite package manager"
export PARALLEL_API_KEY="PARALLEL_API_KEY"
```

```bash Python theme={"system"}
pip install parallel-web
export PARALLEL_API_KEY="PARALLEL_API_KEY"
```

```bash TypeScript theme={"system"}
npm install parallel-web
export PARALLEL_API_KEY="PARALLEL_API_KEY"
```

## Quick start

Every Task API workflow follows three steps: **create** a task run, **wait** for completion, and **retrieve** the result.

```python theme={"system"}
from parallel import Parallel

client = Parallel(api_key="PARALLEL_API_KEY")

# 1. Create a task run
task_run = client.task_run.create(
    input="Stripe",
    task_spec={"output_schema": "The founding year and total funding raised"},
    processor="base"
)

# 2-3. Retrieve the result (blocks until complete)
run_result = client.task_run.result(task_run.run_id, api_timeout=3600)
print(run_result.output)
```

For complete end-to-end examples with all languages, polling, and response handling, see:

> [card] [Enrichment Quickstart](https://docs.parallel.ai/task-api/examples/task-enrichment.md)
>
> Enrich structured data with web intelligence — includes cURL, Python, TypeScript, and async examples

> [card] [Deep Research Quickstart](https://docs.parallel.ai/task-api/examples/task-deep-research.md)
>
> Generate comprehensive reports — includes polling, webhooks, and SSE approaches

## Core concepts

Before diving in, understand these key concepts:

> [card] [Task specs](https://docs.parallel.ai/task-api/guides/specify-a-task.md)
>
> Define your research task using input/output schemas in plain language or JSON

> [card] [Processors](https://docs.parallel.ai/task-api/guides/choose-a-processor.md)
>
> Choose the right processor tier based on research depth and latency requirements

> [card] [Research Basis](https://docs.parallel.ai/task-api/guides/access-research-basis.md)
>
> Every output includes citations, reasoning, and confidence levels for verification

### Output schema types

The Task API supports four output schema types:

| Type | Description | When to Use |
| - | - | - |
| **Text string** | Plain text description (e.g., `"The founding date in MM-YYYY format"`) | Simple lookups, single-field answers |
| **JSON schema** | `{"type": "json", "json_schema": {...}}` | Structured enrichment with multiple typed fields |
| **Text schema** | `{"type": "text"}` with optional `description` | Markdown reports with inline citations |
| **Auto** | `{"type": "auto"}`, or omit `task_spec` entirely | Let the processor determine the best output structure |

See [Specify a Task](https://docs.parallel.ai/task-api/guides/specify-a-task.md) for schema best practices and [Processors](https://docs.parallel.ai/task-api/guides/choose-a-processor.md) for choosing the right processor tier. For Python SDK users, these correspond to `TaskSpecParam`, `JsonSchemaParam`, and `TextSchemaParam` types from `parallel.types`.

## Input and output patterns

The Task API supports flexible input/output combinations to match your use case:

### Question in → Answer out

The simplest pattern: ask a question, get a researched answer.

```python theme={"system"}
task_run = client.task_run.create(
    input="What is the founding date of the United Nations?",
    task_spec={"output_schema": "The founding date in MM-YYYY format"},
    processor="base"
)
# Output: "10-1945"
```

### Question in → Report out

Generate comprehensive markdown reports with inline citations.

```python theme={"system"}
from parallel.types import TaskSpecParam, TextSchemaParam

task_run = client.task_run.create(
    input="Create a market research report on the HVAC industry in the USA",
    processor="ultra",
    task_spec=TaskSpecParam(output_schema=TextSchemaParam())
)
# Output: Multi-page markdown report with citations
```

### Question in → Auto-structured output

Let the processor automatically determine the best output structure.

```python theme={"system"}
task_run = client.task_run.create(
    input="Research the top 5 AI infrastructure companies and their recent funding",
    processor="ultra"
)
# Output: Automatically structured JSON with company profiles, funding details, etc.
```

### Structured input → Structured output

Define explicit input and output schemas for precise control over data enrichment.

```python theme={"system"}
task_run = client.task_run.create(
    input={"company_name": "Stripe", "website": "stripe.com"},
    task_spec={
        "input_schema": {
            "type": "json",
            "json_schema": {
                "type": "object",
                "properties": {
                    "company_name": {"type": "string"},
                    "website": {"type": "string"}
                }
            }
        },
        "output_schema": {
            "type": "json",
            "json_schema": {
                "type": "object",
                "properties": {
                    "founding_year": {"type": "string"},
                    "employee_count": {"type": "string"},
                    "total_funding": {"type": "string"}
                }
            }
        }
    },
    processor="core"
)
```

## Use cases

> [card] [Enrichment](https://docs.parallel.ai/task-api/examples/task-enrichment.md)
>
> Enhance structured data with web intelligence. Start with a spreadsheet or database, add new columns with researched data.

> [card] [Deep Research](https://docs.parallel.ai/task-api/examples/task-deep-research.md)
>
> Conduct open-ended research without structured input. Generate comprehensive reports on any topic.

## Next steps

* [**Enrichment quickstart:**](https://docs.parallel.ai/task-api/examples/task-enrichment.md) Learn how to enrich structured data at scale
* [**Deep Research quickstart:**](https://docs.parallel.ai/task-api/examples/task-deep-research.md) Generate comprehensive research reports
* [**Task Groups:**](https://docs.parallel.ai/task-api/group-api.md) Run multiple tasks concurrently with batch tracking
* [**Streaming Events:**](https://docs.parallel.ai/task-api/task-sse.md) Monitor long-running tasks with real-time progress updates
* [**Webhooks:**](https://docs.parallel.ai/task-api/webhooks.md) Configure HTTP callbacks for task completion notifications
* [**API Reference:**](https://docs.parallel.ai/api-reference/tasks/create-task-run.md) Complete endpoint documentation

## Rate limits

See [Rate Limits](https://docs.parallel.ai/resources/rate-limits.md) for default quotas and how to request higher limits.
