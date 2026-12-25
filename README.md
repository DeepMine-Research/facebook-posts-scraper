# Facebook Posts Scraper

## Switch from Apify's Facebook Posts Scraper in 10 seconds

**From $0.34/1K Facebook posts, $0 start, no login. 5x cheaper than the most used Facebook posts scraper on Apify.** Change one Actor ID and keep your input:

```diff
- run = client.actor("apify/facebook-posts-scraper").call(run_input=run_input)
+ run = client.actor("deepmine/facebook-posts-scraper").call(run_input=run_input)
```

<!-- price-sync: actor=deepmine/facebook-posts-scraper -->
| Price per 1,000 posts | This Actor | `apify/facebook-posts-scraper` | Cheaper |
| --- | ---: | ---: | ---: |
| Free | **$0.45** | $5.00 | 11x |
| Starter | **$0.45** | $4.00 | 8x |
| Scale | **$0.40** | $2.50 | 6x |
| Business | **$0.34** | $2.00 | 5x |
| Start fee | **$0** | $0.001 per run | |

USD per 1,000 posts, Apify Store list prices checked December 24, 2026. The headline is the smallest gap of the four plans, rounded down. Add-ons of the other Actor are left out. You need an Apify account and token to run it.

**Input mapping:** `startUrls`, `resultsLimit`, `captionText`, `onlyPostsNewerThan` and `onlyPostsOlderThan` keep their names. The date filter and video transcripts are in the price. Comments are optional and cost $0.15 per 1,000 on Free and Starter, $0.13 on Scale and $0.12 on Business.

**Ready to import:** [n8n](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/n8n/facebook-posts.json), [Make](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/make/facebook-posts.json) and [MCP](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/mcp/facebook-posts.json) files for this job, the [switch guide](https://preternix.com/switch/facebook-meta/) on [preternix.com](https://preternix.com), or [all templates](https://preternix.com/templates/).

Collect public Facebook page posts with text, timestamps, and engagement counts. These examples call the hosted [Apify Actor](https://apify.com/deepmine/facebook-posts-scraper) and return its default dataset as JSON.

> For comments only, use [Facebook Comments Scraper](https://apify.com/deepmine/facebook-comments-scraper).

> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

## Copy-paste quickstart

Each snippet runs [Facebook Posts Scraper](https://apify.com/deepmine/facebook-posts-scraper) by its permanent Actor ID, `XGivOUAkUfVQgA5h9`, which stays the same even if the Actor is renamed. `maxTotalChargeUsd` stops the run at $0.05, well above what this small test costs at the price above.

Copy your `APIFY_TOKEN` from the [Apify integrations settings](https://console.apify.com/settings/integrations) first.

**Python** (`pip install "apify-client>=2.5"`)

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("XGivOUAkUfVQgA5h9").call(  # Facebook Posts Scraper
    run_input={
        "startUrls": [{"url": "https://www.facebook.com/humansofnewyork"}],
        "resultsLimit": 5,
    },
    max_total_charge_usd=Decimal("0.05"),
)
if not isinstance(run, dict):  # apify-client 3 returns an object
    run = {"defaultDatasetId": run.default_dataset_id}
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

**Node.js or TypeScript** (`npm install apify-client`, save as `quickstart.mjs` or `quickstart.mts`)

```typescript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('XGivOUAkUfVQgA5h9').call( // Facebook Posts Scraper
  {
    startUrls: [{ url: 'https://www.facebook.com/humansofnewyork' }],
    resultsLimit: 5,
  },
  { maxTotalChargeUsd: 0.05 },
);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**cURL** (waits for the run, then prints the dataset as JSON)

```bash
curl -sS -X POST "https://api.apify.com/v2/acts/XGivOUAkUfVQgA5h9/run-sync-get-dataset-items?maxTotalChargeUsd=0.05" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"startUrls":[{"url":"https://www.facebook.com/humansofnewyork"}],"resultsLimit":5}'
```

**n8n** (copy the block, click the canvas, press Ctrl+V)

```json
{
  "nodes": [
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.apify.com/v2/acts/XGivOUAkUfVQgA5h9/run-sync-get-dataset-items?maxTotalChargeUsd=0.05",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBearerAuth",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "{\"startUrls\":[{\"url\":\"https://www.facebook.com/humansofnewyork\"}],\"resultsLimit\":5}",
        "options": {
          "timeout": 310000
        }
      },
      "id": "7b09a60f-ddb8-5239-bf6b-b17458c4c27c",
      "name": "Facebook Posts Scraper",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        0,
        0
      ]
    }
  ],
  "connections": {}
}
```

Open the node and create a **Bearer Auth** credential with your Apify token. Every result row becomes one n8n item.

**Make** (add the **HTTP** app, module **Make a request**)

| Setting | Value |
| --- | --- |
| URL | `https://api.apify.com/v2/acts/XGivOUAkUfVQgA5h9/run-sync-get-dataset-items?maxTotalChargeUsd=0.05` |
| Method | `POST` |
| Header | Name `Authorization`, value `Bearer YOUR_APIFY_TOKEN` |
| Body type | `Raw`, content type `JSON (application/json)` |
| Request content | `{"startUrls":[{"url":"https://www.facebook.com/humansofnewyork"}],"resultsLimit":5}` |
| Parse response | `Yes` |
| Timeout | `300` |

Add an **Iterator** on `Data` to get one bundle per row. The n8n node and the Make module wait up to 5 minutes. For longer runs, start the run with `/runs` and read its dataset when it has finished.

**Claude, Cursor and other MCP clients** (sign in to Apify when asked)

```json
{
  "mcpServers": {
    "apify-facebook-posts-scraper": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=call-actor,deepmine/facebook-posts-scraper"
    }
  }
}
```

`call-actor` is the tool that accepts a spend cap, so ask your assistant to cap the run at $0.05.

Ready inputs in [examples/presets](examples/presets), each checked against the Actor's input schema on December 24, 2026:

- [`quickstart.json`](examples/presets/quickstart.json): the input above, the 5 newest posts of one Page.
- [`page-posts-last-30-days.json`](examples/presets/page-posts-last-30-days.json): up to 20 posts from the last 30 days.
- [`posts-with-comments.json`](examples/presets/posts-with-comments.json): 5 posts with up to 10 comments each.

The same ID is on the Actor's **API** tab in Apify Console. The name `deepmine/facebook-posts-scraper` works too (`deepmine~facebook-posts-scraper` in REST URLs).

## Quick start

Set `APIFY_TOKEN` in your shell from your [Apify integrations settings](https://console.apify.com/settings/integrations). Run one command from the repository root. Each starts a separate, billable run.

| Client | Command |
| --- | --- |
| [Python 3.10+](examples/python/run.py) | `python3 examples/python/run.py` |
| [Node.js 20+](examples/node/run.mjs) | `node examples/node/run.mjs` |
| [curl 7.55+ and Bash](examples/curl/run.sh) | `bash examples/curl/run.sh` |

Append `--dry-run` to preview the input without a token or network request. To use your own input, pass its JSON file path as an argument. For runs that take longer than five minutes, use the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) and fetch the finished run’s dataset.

<details>
<summary>Call the API directly</summary>

Run from the repository root with `APIFY_TOKEN` set. Each snippet uses the same example input.

**Python**

```python
import json
import os
from pathlib import Path
from urllib.request import Request, urlopen

request = Request("https://api.apify.com/v2/acts/deepmine~facebook-posts-scraper/run-sync-get-dataset-items",
                  data=Path("examples/input.json").read_bytes(),
                  headers={"Content-Type": "application/json"})
request.add_unredirected_header("Authorization", f"Bearer {os.environ['APIFY_TOKEN']}")
with urlopen(request, timeout=310) as response:
    print(json.load(response))
```

**JavaScript (Node.js)**

```javascript
import { readFile } from 'node:fs/promises';

const response = await fetch('https://api.apify.com/v2/acts/deepmine~facebook-posts-scraper/run-sync-get-dataset-items', {
  method: 'POST',
  headers: { Authorization: `Bearer ${process.env.APIFY_TOKEN}`, 'Content-Type': 'application/json' },
  body: await readFile('examples/input.json'),
  redirect: 'error',
});
if (!response.ok) throw new Error(`Apify returned HTTP ${response.status}`);
console.log(await response.json());
```

Save the JavaScript as an `.mjs` file and run it with Node.js.

**curl (Bash)**

```bash
curl --disable --silent --show-error --fail --max-time 310 \
  --header 'Content-Type: application/json' --header @- \
  --data-binary @examples/input.json \
  'https://api.apify.com/v2/acts/deepmine~facebook-posts-scraper/run-sync-get-dataset-items' <<< "Authorization: Bearer ${APIFY_TOKEN:?Set APIFY_TOKEN}"
```

</details>

## Example input

Read up to five posts from a public page. Comment collection is off. See the [input form](https://apify.com/deepmine/facebook-posts-scraper/input-schema) for more options.

```json
{
  "startUrls": [
    {
      "url": "https://www.facebook.com/humansofnewyork"
    }
  ],
  "resultsLimit": 5,
  "includeComments": false
}
```

## Output fields

Selected fields from the hosted dataset definition. Availability varies by record and input settings.

| Field | Meaning |
| --- | --- |
| `postId` | Post ID |
| `pageName` | Page name |
| `text` | Post text |
| `url` | Post URL |
| `time` | Publication time |
| `likes` | Observed like count |
| `shares` | Observed share count |

## Pricing

USD per 1,000 events, checked December 24, 2026. Your Apify plan sets the price. Check [current pricing](https://apify.com/deepmine/facebook-posts-scraper/pricing) before running at scale.

| Event | Free | Starter | Scale | Business | Platinum | Diamond | When charged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Post | $0.45 | $0.45 | $0.40 | $0.34 | $0.34 | $0.34 | One Facebook post in your dataset, with every field. Charged once per post per run, however many inputs list it. Date filters are free. |
| Comment | $0.15 | $0.15 | $0.13 | $0.12 | $0.12 | $0.12 | One comment or reply in the Comments dataset. Only when 'Get comments of each post' is on. |

## MCP

Merge the `mcpServers` entry from [this config](mcp/config.json) into your Claude Desktop or Cursor configuration. Replace `YOUR_APIFY_TOKEN` in your local copy. The [Apify MCP server](https://docs.apify.com/mcp) runs via `npx` and requires Node.js 22 or later.

```json
{
  "mcpServers": {
    "facebook-posts-scraper": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server@0.23.0",
        "--tools",
        "deepmine/facebook-posts-scraper",
        "--no-telemetry-enabled"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Example prompt: Find five public posts from Humans of New York without comments. Return text, URLs, and share counts.

## n8n

Import [workflow.json](n8n/workflow.json). In **Run Actor**, select a Header Auth credential with header name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your own token. Start the manual trigger to fetch the example dataset.

The companion examples use the [MIT License](LICENSE).
