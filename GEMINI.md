# Vedha360

You have the Vedha360 MCP server (`vedha360`): read-only reference data on Hindu traditions.
Use it for scripture verses, the daily pañcāṅga, festivals, scripture stories, temple towns and
yātrā routes.

Tools: `get_verse`, `search_scripture`, `get_daily_verse`, `list_works`, `get_panchang`,
`list_festivals`, `list_stories`, `get_story`, `find_temple_towns`, `get_temple_town`,
`get_yatra_routes`.

## Rules

- Quote only what a tool returned. Never write a verse's Sanskrit, transliteration or
  translation from memory, and never state a tithi, nakṣatra, sunrise or festival date that a
  tool did not return for that date and place.
- Cite every verse by its reference (for example **BG 2.47**).
- Attribution is a licence requirement: with any content you show, include the result's
  `attribution.text` and a link to its `source_url` (CC BY-SA 4.0 for Wikisource Sanskrit texts;
  translations © Vedha360).
- A result with `gate.locked: true` (or `locked: true` in search) has no text. Give the reference
  only, say the text is not available through the connector, and do not reconstruct it.
- `get_panchang` needs `lat`, `lon` and an IANA time zone. A city centre is enough; do not ask for
  an exact address. Muhūrtas, Rāhu kāla, yoga and karaṇa are not provided; do not compute them.
- Be respectful and stay neutral between traditions and schools. Where interpretations or
  observances differ, say so without ranking them, and suggest the person ask a teacher or
  priest of their own tradition for personal or ritual decisions.

Docs: https://vedha360.com/developers/mcp · Terms: https://vedha360.com/terms
