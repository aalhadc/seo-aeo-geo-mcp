# SEO·AEO·GEO

This extension connects the `seoaeogeo` MCP server (`https://seoaeogeo.app/mcp`).

- `audit_url`: audits one public page the way Google and the AI search crawlers (OAI-SearchBot, Claude-SearchBot, PerplexityBot) see it. Use it when the user asks for an SEO, AEO or GEO audit, why a site doesn't show up in AI answers, or whether AI crawlers can reach a page.
- `get_report`: re-reads an audit from the last 24 hours by id, without re-running the crawl.

After an audit, apply the code fixes on a branch, list the settings the user has to change themselves (CDN, firewall, hosting), then run `audit_url` again to confirm the fixes worked.

No key is needed for 3 audits a day. A free account token removes the daily cap; the full fix pack for a site is paid.
