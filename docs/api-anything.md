# API Anything

**Package:** [`api-anything`](https://github.com/goodnight000/api-anything)
(MIT). Installed globally via npm, runs locally. Free, no token.

## What it does

Gives an agent JSON reads for websites that have no API. It loads a page in a
headless browser for two example inputs, finds the request the page's own
frontend sends, and turns what changed into parameters. Later calls replay that
request with plain HTTP (tier 1), fall back to fetching inside a browser page
(tier 2), or render the page (tier 3, reads only). When a site changes, it
re-learns the request and keeps the fix only if the replay succeeds.

114 sites / 323 read operations are bundled. Writes are refused unless the
server runs with `--allow-writes`.

## What it is not

Not a network monitor. `api-anything capture <url>` + `inspect <capture> <id>`
show one page load's requests and a response body (cookies/tokens shown as
refs), and `call ... --changes` diffs an operation's *data* between runs. For
live request/response inspection use Chrome DevTools MCP or Playwright MCP.

## Setup

`setup.py install api-anything` runs `npm install -g api-anything` and sets
`API_ANYTHING_LOCAL_ONLY=1`. `setup.py wire <harness>` registers
`api-anything mcp` (via `cmd /c` on Windows).

Local-only stops every request to the shared catalog: no searches, pulls,
reports, verification or sharing. To opt in, remove the variable and run
`api-anything setup --share` (sharing sends learned public operations and
anonymous call reports, never arguments or data).

Sessions imported with `api-anything login` and saved captures are encrypted
(DPAPI on Windows).

## Use

```sh
api-anything call hacker-news search query=sqlite --fields title,url --max-tier 1
api-anything learn 'https://lobste.rs/domains/{domain}' \
  --args domain=github.com --args2 domain=arxiv.org --args3 domain=youtube.com
```

MCP tools: `list_sites`, `list_operations`, `call_operation`, `call_batch`,
`get_job`, `site_status`, `get_result`, `login`.

Respect each site's terms of service.
