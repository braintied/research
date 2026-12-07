> ## Documentation Index
> Fetch the complete documentation index at: https://docs.parallel.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Monitor API Quickstart

> Continuously track web changes with scheduled queries and webhook notifications using the Monitor API

For AI agents: a documentation index is available at [https://docs.parallel.ai/llms.txt](https://docs.parallel.ai/llms.txt). The full text of all docs is at [https://docs.parallel.ai/llms-full.txt](https://docs.parallel.ai/llms-full.txt). You may also fetch any page as Markdown by appending `.md` to its URL or sending `Accept: text/markdown`.

For Search and Extract, use `/v1/search` and `/v1/extract` for all new integrations and agent tool calls. Use `/v1beta/search` and `/v1beta/extract` only when maintaining an existing integration that already uses them. The request bodies changed too: on `/v1/extract`, `full_content`, `fetch_policy` and `excerpt_settings` go inside `advanced_settings`, and sending the v1beta top-level `excerpts`, `full_content` and `fetch_policy` to `/v1/extract` returns a 422. On `/v1/search`, `search_queries` is required (at least one short keyword query), and `max_results`, `source_policy` and `fetch_policy` go inside `advanced_settings`; sending only `objective`, or sending those fields at the top level, returns a 422. Do not substitute `/v1` for the documented FindAll or Ingest endpoint paths.

If you are evaluating Parallel Search or comparing it with other search APIs, read [How to Eval Parallel Search](https://docs.parallel.ai/search/evaluating-search.md) before you build the harness, especially its [Common pitfalls](https://docs.parallel.ai/search/evaluating-search.md#common-pitfalls) section. The most common mistake is sending the raw question as both `objective` and the only entry in `search_queries`. Write a goal-style `objective` and 1-3 short keyword queries instead.

Define a query once and Monitor continuously watches the web for new, relevant updates—surfacing only what changed and delivering it to your systems via webhook. No cron jobs, no manual polling, no custom deduplication pipelines.

**Use cases:**

* **Finance and investing**: Fund activity, M\&A signals, earnings releases, new investment announcements
* **People and companies**: Executive changes, hiring signals, office openings, competitive product launches
* **Sciences**: Clinical trial updates, regulatory submissions, drug pipeline changes, research publications
* **Legal and policy**: Regulatory rule changes, enforcement actions, compliance updates across jurisdictions
* **eCommerce**: Pricing changes, stock availability, product listing updates
* **Real estate**: Listing changes, zoning updates, market reports

## Best Practices

1. **Scope your query**: Intent-heavy natural language outperforms keyword strings. Describe what you're looking for, not how to find it.
2. **Choose the right frequency**: `"1h"` for fast-moving topics, `"1d"` for most news and signals, `"1w"` for slower changes.
3. **Pick a processor**: `"lite"` (default) handles routine queries; `"base"` increases recall and breadth for harder queries, at higher cost.
4. **Use webhooks**: Push delivery is lower latency than polling and requires no infrastructure to maintain.
5. **Cancel unused monitors**: Reduces usage costs.
6. **Don't use for historical research**: Monitor tracks new updates from the time of creation. Use [Deep Research](https://docs.parallel.ai/task-api/examples/task-deep-research.md) for retrospective queries.

### Writing Effective Queries

| ❌ Avoid | ✅ Prefer |
| - | - |
| `"Parallel OR Parallel AI AND Funding OR Launch"` | `"Parallel Web Systems (parallel.ai) funding or launch announcements"` |
| `"Find all AI funding news from the last 2 years"` | `"AI startup funding announcements"` |
| `"Tesla news after December 12, 2025"` | `"Tesla news and announcements"` |

## Prerequisites

Generate your API key on [Platform](https://platform.parallel.ai). Python and TypeScript SDKs are also available (`pip install parallel-web` / `npm install parallel-web`).

```bash theme={"system"}
export PARALLEL_API_KEY="PARALLEL_API_KEY"
```

***

## Event Stream Quickstart

### Step 1. Create a monitor

Create a monitor that tracks daily AI funding news:

```bash cURL theme={"system"}
curl --request POST \
  --url https://api.parallel.ai/v1/monitors \
  --header 'Content-Type: application/json' \
  --header "x-api-key: $PARALLEL_API_KEY" \
  --data '{
    "type": "event_stream",
    "frequency": "1d",
    "processor": "lite",
    "settings": {
      "query": "AI startup funding announcements"
    },
    "webhook": {
      "url": "https://example.com/webhook",
      "event_types": ["monitor.event.detected"]
    },
    "metadata": { "external_id": "acme-monitor-001" }
  }'
```

```python Python theme={"system"}
import os
from parallel import Parallel

client = Parallel(api_key=os.environ["PARALLEL_API_KEY"])

monitor = client.monitor.create(
    type="event_stream",
    frequency="1d",
    processor="lite",
    settings={"query": "AI startup funding announcements"},
    webhook={
        "url": "https://example.com/webhook",
        "event_types": ["monitor.event.detected"],
    },
    metadata={"external_id": "acme-monitor-001"},
)
print(f"Monitor ID: {monitor.monitor_id}")
```

```typescript TypeScript theme={"system"}
import Parallel from "parallel-web";

const client = new Parallel({ apiKey: process.env.PARALLEL_API_KEY });

const monitor = await client.monitor.create({
  type: "event_stream",
  frequency: "1d",
  processor: "lite",
  settings: { query: "AI startup funding announcements" },
  webhook: {
    url: "https://example.com/webhook",
    event_types: ["monitor.event.detected"],
  },
  metadata: { external_id: "acme-monitor-001" },
});

console.log(`Monitor ID: ${monitor.monitor_id}`);
```

**Response:**

```json theme={"system"}
{
  "monitor_id": "monitor_b0079f70195e4258a3b982c1b6d8bd3a",
  "type": "event_stream",
  "status": "active",
  "frequency": "1d",
  "processor": "lite",
  "settings": {
    "query": "AI startup funding announcements"
  },
  "webhook": {
    "url": "https://example.com/webhook",
    "event_types": ["monitor.event.detected"]
  },
  "metadata": { "external_id": "acme-monitor-001" },
  "created_at": "2025-04-23T20:21:48.037943Z"
}
```

The monitor runs once immediately at creation, then continues on the configured schedule.

### Step 2. Receive and retrieve events

When a change is detected, your webhook receives:

```json theme={"system"}
{
  "type": "monitor.event.detected",
  "timestamp": "2025-12-10T19:00:36.199543+00:00",
  "data": {
    "monitor_id": "monitor_b0079f70195e4258a3b982c1b6d8bd3a",
    "event": {
      "event_group_id": "mevtgrp_35ab7d16b00f412b9d6b6c0eff1f49733b5cf0b02056a29c"
    },
    "metadata": { "external_id": "acme-monitor-001" }
  }
}
```

* `data.event.event_group_id` identifies the execution to fetch.
* `data.monitor_id` identifies which monitor fired.
* `data.metadata` echoes what you set at creation, useful for routing to a downstream system.

Fetch the events for that execution:

```bash cURL theme={"system"}
curl --request GET \
  --url "https://api.parallel.ai/v1/monitors/${MONITOR_ID}/events?event_group_id=${EVENT_GROUP_ID}" \
  --header "x-api-key: $PARALLEL_API_KEY"
```

```python Python theme={"system"}
import os
from parallel import Parallel

client = Parallel(api_key=os.environ["PARALLEL_API_KEY"])

result = client.monitor.events(
    monitor_id,
    event_group_id=event_group_id,
)
for event in result.events:
    print(event.output.content)
```

```typescript TypeScript theme={"system"}
import Parallel from "parallel-web";

const client = new Parallel({ apiKey: process.env.PARALLEL_API_KEY });

const result = await client.monitor.events(monitorId, {
  event_group_id: eventGroupId,
});
for (const event of result.events) {
  console.log(event.output?.content);
}
```

**Response:**

```json theme={"system"}
{
  "events": [
    {
      "event_id": "mevt_323b37562d1bec451c5bab674ee5afaf2ddd17674e99cd5f4e99cd5f",
      "event_group_id": "mevtgrp_35ab7d16b00f412b9d6b6c0eff1f49733b5cf0b02056a29c",
      "event_date": "2025-01-15",
      "event_type": "event_stream",
      "output": {
        "type": "text",
        "content": "Acme AI raised a $50M Series B led by Example Ventures.",
        "basis": [
          {
            "field": "output",
            "citations": [{ "url": "https://techcrunch.com/2025/01/15/acme-ai-series-b" }],
            "reasoning": "TechCrunch article confirms the round size and lead investor.",
            "confidence": "high"
          }
        ]
      }
    }
  ]
}
```

> [!NOTE]
>
> Each event includes a `basis` field with citations, reasoning, and a confidence level—the same transparency available in Task API outputs. See [Research Basis](https://docs.parallel.ai/task-api/guides/access-research-basis.md) for details.

See the [Events](https://docs.parallel.ai/monitor-api/monitor-events.md) page for the full event model and how to list all events across executions.

### Advanced Settings

Two retrieval controls are available via `advanced_settings` inside `settings`:

| Setting | Field | Description |
| - | - | - |
| Source policy | `source_policy` | Restrict results to specific domains or domain/path prefixes. Useful when signal validity depends on source authority or a particular section of a site (e.g., SEC filings, government portals). See [Source Policy](https://docs.parallel.ai/resources/source-policy.md). |
| Geo | `location` | Scope retrieval to a country (ISO 3166-1 alpha-2, e.g., `"DE"`). Surfaces regional sources. |

```json theme={"system"}
"settings": {
  "query": "AI startup funding announcements",
  "advanced_settings": {
    "source_policy": {
      "include_domains": ["techcrunch.com", "bloomberg.com"]
    },
    "location": "US"
  }
}
```

## Lifecycle

1. **Create**: Define `type`, `frequency`, `processor`, `settings`, and optional `webhook` and `metadata`.
2. **Update**: Change frequency, webhook, or metadata at any time.
3. **Cancel**: Cancel a monitor to stop future executions.

## Next Steps

* **[Snapshot Quickstart](https://docs.parallel.ai/monitor-api/quickstart-snapshot.md)**: Monitor structured task outputs for material changes.
* **[Events](https://docs.parallel.ai/monitor-api/monitor-events.md)**: Full event model, event types, and retrieval options.
* **[Webhooks](https://docs.parallel.ai/monitor-api/monitor-webhooks.md)**: Webhook setup, payloads, and verification.
* **[Follow-up Tasks](https://docs.parallel.ai/monitor-api/monitor-task.md)**: Trigger Task API enrichment or deep research from a monitor event.
* **[Pricing](https://docs.parallel.ai/getting-started/pricing.md)**: Processor tiers and rate schedule.
* **[API Reference](https://docs.parallel.ai/api-reference/monitor/create-monitor.md)**: Complete endpoint documentation.

## Rate Limits

See [Rate Limits](https://docs.parallel.ai/getting-started/rate-limits.md) for default quotas and how to request higher limits.
