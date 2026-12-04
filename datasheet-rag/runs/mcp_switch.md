# Project 3: turn the MCP search on and off

The deployed server stays up between demos with the search off. Off, every search gets the readable "switched off"
text and reaches no paid service (no DynamoDB count, no Aurora wake, no Bedrock call). Login, the metadata document
and the tool list still answer, so the claude.ai connector stays set up.

## Turn on (before a demo)

1. Lambda → `datasheet-mcp` → Configuration → Environment variables → Edit.
2. Set `MCP_SEARCH_ENABLED` to `true` → Save. The next call uses it.
3. 2 to 5 minutes before the demo, ask one question in claude.ai to wake Aurora (the first search after a pause gets
   "try again" after about 23 s; Claude retries by itself).

## Turn off (after the demo)

Same place: set `MCP_SEARCH_ENABLED` to `false` → Save.

## Check

- In claude.ai, ask a question: off, Claude says the search is switched off.
- Or CloudWatch → log group `/aws/lambda/datasheet-mcp`: the `"phase": "end"` line has `"search_enabled": true` or `false`.
- A value other than `true` or `false` (for example `ture`) makes every call fail with 500, and the log names the
  setting. Fix the value.
