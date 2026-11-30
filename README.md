# Facebook Posts Scraper

Collect public Facebook page posts with text, timestamps, and engagement counts. These examples call the hosted [Apify Actor](https://apify.com/deepmine/facebook-posts-scraper) and return its default dataset as JSON.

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

USD per 1,000 events, checked on 2026-11-30 (UTC). Your Apify plan determines the tier. Check [current pricing](https://apify.com/deepmine/facebook-posts-scraper/pricing) before running at scale.

| Event | FREE | BRONZE | SILVER | GOLD | PLATINUM | DIAMOND | When charged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Post | $1.79 | $1.49 | $1.19 | $0.79 | $0.79 | $0.79 | One Facebook post in your dataset, with every field. Charged once per post per run, however many inputs list it. Date filters are free. |
| Comment | $0.24 | $0.24 | $0.24 | $0.24 | $0.24 | $0.24 | One comment or reply in the Comments dataset. Only when 'Get comments of each post' is on. |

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
