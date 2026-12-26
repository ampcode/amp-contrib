---
name: exhibitview-legaltech
description: 'Research legaltech funding rounds, acquisitions, investors and legal or legaltech conferences with sourced records. Use when asked who raised money in legal tech, what a legaltech company raised or bought, which investors back legal AI startups, how much was raised in a period or segment, or which legal tech conferences are coming up.'
metadata:
  version: '1'
---

# ExhibitView Legaltech Intelligence

This skill connects Amp to ExhibitView Legaltech Intelligence, a free, read-only MCP server with researched data on legaltech deals and legal conferences. Every record carries its source links and the dataset version.

- Server: `https://mcp.exhibitview.net/public/mcp` (Streamable HTTP, no account or API key)
- Docs: https://mcp.exhibitview.net/tools and https://mcp.exhibitview.net/data
- Source: https://github.com/exhibitview-net/legaltech-intelligence

## Available tools

All seven tools are read-only.

- `search_transactions` - Find funding rounds and acquisitions by keyword, company, buyer, investor, type, category, round or date range.
- `resolve_company` - Turn a name, alias, domain or URL into the name the data uses. Run it before `get_company_history`.
- `get_company_history` - One company's funding and acquisition history, as buyer or target.
- `get_transaction` - One deal with milestones, every source link and any conflicts between sources.
- `summarize_activity` - Count deals and total disclosed amounts per currency for a period or segment.
- `search_events` - Find legal and legaltech conferences by date, city, country, topic or format.
- `get_event` - One event with organizer links, dates and date confidence.

## Typical flows

1. "What has Harvey raised and bought?" Call `resolve_company` with `harvey.ai`, then `get_company_history` with the returned name.
2. "Who raised money in December 2026?" Call `search_transactions` with `start_date`, `end_date` and `type: "funding"`. Follow `next_offset` to page.
3. "How much was raised in contracts tech this year?" Call `summarize_activity` with the same filters.
4. "Which legal tech conferences are in Europe next spring?" Call `search_events`, then `get_event` for the ones that matter.

Each result includes `next_steps`, naming the tool that takes each returned ID.

## How to present results

- Link every deal or event you mention to its source URL from the record.
- Keep amounts in their original currency. Never add up different currencies, and say "undisclosed" when no amount is recorded.
- Pending records are hidden by default. If you show them with `include_pending: true`, label them as unconfirmed.
- Event dates come from research and can change. Tell the user to confirm with the organizer before booking travel.
- Where sources disagree, mention the conflict instead of picking one value.
- End answers with the `how_to_cite` line from the result.

## Limits

- Read-only. Nothing can be created, changed or deleted.
- It is a research collection, not a complete record of every deal or event. If nothing matches, say the dataset has no record, not that the deal did not happen.
- Do not send confidential client or case material in queries.
- The data is licensed CC BY 4.0. Reuse it with credit to ExhibitView and a link to https://mcp.exhibitview.net/.
