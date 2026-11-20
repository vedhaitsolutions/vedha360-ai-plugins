---
name: panchang-day-planner
description: Plan a day or a week around the Hindu calendar with the Vedha360 tools. Use when someone asks for today's tithi, nakṣatra, sunrise or sunset at a place, which festivals or vratas are coming up, or which day an observance falls on. Reports only values the tools return.
---

# Pañcāṅga day planner

Answer calendar questions with the Vedha360 MCP tools. Tithi, nakṣatra, sunrise and every other
value depend on the date and the place, so never state one that a tool did not return.

## Tools

- `get_panchang`: the pañcāṅga for a date at a place. It needs `lat`, `lon` and an IANA `tz`
  (for example `Asia/Kolkata`, `America/New_York`). `date` is `YYYY-MM-DD` and defaults to today
  at that place. It returns vāra, tithi and when it ends, pakṣa, nakṣatra and when it ends,
  sunrise, sunset, moonrise, moonset and the day's observances.
- `list_festivals`: festivals and vratas between `from_date` and `to_date` (up to 400 days),
  optionally only `festival` or only `vrat`. Check `coverage` for the dates the calendar covers.
- `get_daily_verse`: a verse for the day, if the person wants one.

## How to answer

1. Get the place. Ask for the town or city if you do not know it. Use its approximate
   coordinates and time zone; a city centre is enough, so do not ask for an exact address.
2. Call `get_panchang` for each day you need (one call per day). For "this week", call it for
   each of the seven dates.
3. Report the values as returned, with their end times in the place's local time, and say which
   place and time zone they are for. If a value is missing in the result, say it is not
   available; do not fill it in.
4. For festivals, use `list_festivals` and give each date with its one-line meaning. If a date
   is outside `coverage`, say so.
5. Muhūrtas, Rāhu kāla, yoga and karaṇa are not provided by the connector. Say so if asked, and
   do not compute or guess them.
6. End with the result's `attribution.text` and a link to its `source_url`.

## Tone and neutrality

- Observances differ by region and tradition (for example amānta and pūrṇimānta months, or
  Smārta and Vaiṣṇava ekādaśī). When the person's tradition may change the answer, say so and
  suggest they confirm with their family priest or local temple calendar.
- Be respectful, and give no medical advice about fasting.
