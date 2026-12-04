# Project 3 Layer 8c: measurements of the deployed MCP server

Measured 2026-12-04, 21:51 to 22:23 UTC, against the deployed server (`datasheet-mcp` Lambda behind the HTTP API,
Aurora Serverless v2 with auto-pause after 300 s, Cohere Rerank 3.5 on Bedrock). The script is
`scripts/mcp_measure.py`; its rows are in `runs/mcp_measure.csv` (not in git). Lambda times are from the CloudWatch
`REPORT` lines; round trips are measured on the PC in Canada (time from sending the request to the full reply).

The searches use datasheet "all". On the MCP Lambda "all" covers the four datasheets and the eight AWS guides
(`SEARCH_SOURCES=curated,guide`), so guide passages compete for the top 10.

## Summary

| Measure | 512 MB | 1024 MB |
|---|---|---|
| Warm list: success | 20 of 20 | 20 of 20 |
| Warm list: right page among the 10 passages (18 answerable; 2 have no answer) | 18 of 18 | 18 of 18 |
| Warm round trip, median (slowest) | 0.69 s (1.18 s) | 0.55 s (0.86 s) |
| Warm Lambda time, median (slowest), from `REPORT` | 433 ms (968 ms) | 319 ms (627 ms) |
| Lambda cold start (`Init Duration`) | 3.25 s | 3.24 s, 3.24 s, 3.25 s |
| Memory used (most) | 183 MB | 184 MB |
| First search after Aurora paused | 23.6 s, readable "try again" (Layer 7, 2026-11-21) | 23.5 s, readable "try again" (`not_ready`), no 504 |
| Retry 30 s later | 1.1 s, ok (Layer 7) | 2.8 s, ok, right page |

The first warm list (512 MB) made the paid reranks: 12 of the 20 questions had guide passages among their candidates
that were never scored (`estimate`: 0 to embed, 12 rerank calls). Its wake-up call (q01) took 5.9 s, with a Lambda
cold start. The 1024 MB list was fully cached.

**Decision (Ibrahim, 2026-12-04): 512 MB.** 1024 MB makes a warm call about 0.1 s faster and does not change the cold
start (the 3.2 s is spent importing Python packages). The cost per call is about 50% more Lambda compute (1 GB ×
0.32 s against 0.5 GB × 0.43 s). Both differences are small; 512 MB is the cheaper one.

## Limits

| Test | Result |
|---|---|
| 4 quick searches at the start of a minute (`limits`) | 1 to 3 ok (0.43 to 0.63 s); the 4th refused in 0.20 s: "Too many searches this minute (the limit is 3 a minute for each user). Wait about ..." |
| Same through `mcp_login.py --deployed` | searches 2 to 4: 200, 200, refused with the same text |
| Shared rerank slot (seen in claude.ai) | one refusal at 22:22:19 (`limit mcp-rerank refused`), when Claude sent two searches 2 s apart for the comparison question; Claude still answered correctly |
| `GET /mcp` | gateway 404 `{"message":"Not Found"}`, the Lambda does not run |

**Decision (Ibrahim, 2026-12-04): both limits stay at 3 a minute.** The per-user limit was never reached by Claude.
The rerank limit follows the account's Bedrock quota for Cohere Rerank; raising it would need a quota increase.

## Login (deployed)

| Test | Result |
|---|---|
| No token | 401, `WWW-Authenticate: Bearer error="invalid_token" ... resource_metadata="https://<api>/.well-known/oauth-protected-resource/mcp"` |
| Garbage token (`not.a.token`) | 401, same header |
| Metadata document | 200: `resource` = the MCP URL, `authorization_servers` = the Cognito pool, `scopes_supported` = `<MCP URL>/search` |
| Real Cognito login with `resource=`, scope `<MCP URL>/search` | token has `aud` = the MCP URL; search 200 in 0.3 s (LM35 pages 10, 4, 7) |
| Real Cognito login, wrong scope `datasheets/search` | Cognito issues the token (no `aud`); the server refuses it: 401 with `resource_metadata` |
| Expired, ID token, wrong issuer, wrong client, wrong `aud` | not run deployed: covered by the 90 tests with generated keys in `tests/test_mcp_auth.py` |

## Claude (claude.ai, one chat, 2026-12-04 22:20 to 22:23 UTC)

Claude connected with the 2025-11-25 `initialize` check (401, as expected), then every request in the 2026-07-28 style
(`server/discover`, `tools/list`, `resources/list`, `prompts/list`, `tools/call`; user agent `Claude-User`). Every
Claude request carried a token with `aud` (`token_aud_present` true): **Claude sends `resource=`** (settled).

| Question | Claude's answer | Cited | Right? |
|---|---|---|---|
| q01 LM35 absolute maximum supply voltage | +35 V (and −0.2 V) | LM35 p. 4 | yes |
| q10 TCTH0xxxE operating supply range | 1.7 V to 5.5 V | TCTH p. 2 | yes |
| q17 ESP32 Deep-sleep, RTC timer and RTC memory | 10 µA | ESP32 p. 5 | yes; Claude said the p. 30 table row came back without its value |
| q29 STM32F205 total current into VDD | 120 mA | STM32 p. 70 | yes |
| q41 faster CPU, STM32F205 or ESP32 | ESP32, 240 MHz against 120 MHz | ESP32 p. 26, STM32 p. 14 | yes |

6 `tools/call` requests, all 200, Lambda time 0.28 to 2.1 s; Aurora was awake, so no "try again". Two new Lambda
instances started during the chat (cold starts 3.24 s and 3.25 s, while Claude listed tools).

- **Structured versus text-only (decided: structured stays).** Claude read the passages and cited document and page
  from them on every answer.
- **Aurora wake budget (decided: keep).** The cold trial again ended with the readable "try again" in 23.5 s and the
  retry succeeded; in 8b Claude retried by itself both times.
- Found, not fixed (Project 2 retrieval): the ESP32 p. 30 table row "RTC timer + RTC memory" is chunked without its
  value, so Claude answered from the general figure on p. 5 and said so.

## Cost

Bedrock: at most 12 reranks for the first warm list ($0.024) plus the claude.ai searches (new query texts, at most 6
reranks, $0.012): **under $0.04**. Aurora: four wakes (estimate, the 21:51 list, the 22:10 cold trial, held awake to
22:28), about one hour awake at 0.5 ACU, about $0.06. Lambda and DynamoDB: a fraction of a cent.
