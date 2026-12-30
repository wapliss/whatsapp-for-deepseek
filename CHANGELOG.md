# Changelog

All notable changes to the Wapliss WhatsApp bundle for DeepSeek Harness.
Created and maintained by netdigitaltech.

## 1.1.0 (2026-12-30)

- Skill and README now match the server: 22 tools, adding `reply_message`,
  `send_reaction`, `edit_message`, `delete_message`, `mark_read` and
  `set_typing`. Deleting and editing need a clear yes from the user.
- The skill reads the `status` of each send (`sent`, `queued`, `failed`) and
  explains plan limits (`plan_limit`, `new_contact_limit`) instead of retrying.
- README: current Free plan (3 chats you choose, 30 days, 200 assistant reads
  per day, 10 full files per week), the new-contact limit, 120 calls per minute
  and direct links to the guides.
- Same MCP server URL and sign-in.

## 1.0.1 (2026-11-10)

- Documentation: README rewritten with compatibility table, quick start,
  example prompts, FAQ, troubleshooting and links to the other Wapliss plugins.
- Metadata: author netdigitaltech, homepage `wapliss.com/integrations#deepseek`,
  more search keywords. No change to the bundle row or the tools.


## 1.0.0 (2026-11-10)

- First release: configuration-only DeepSeek Harness bundle for the Wapliss MCP
  server (`https://wapliss.com/mcp/v1`), 16 tools as `mcp__wapliss__*`.
- Authentication with a personal Wapliss API key (`WAPLISS_API_KEY`); the row
  stays disabled without it.
- Locales: en, es, pt, zh, fr, de, ja, ru. Icon 512x512 PNG.
- Skill `wapliss-whatsapp` (dsh skill-filesystem format).
- `scripts/validate.py` with static and `--live` checks.
- Tested with `@deepseek-ai/dsh` 0.2.2-rc.1 (headless and web profiles).
