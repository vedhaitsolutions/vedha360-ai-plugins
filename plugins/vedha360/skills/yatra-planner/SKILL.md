---
name: yatra-planner
description: Plan a pilgrimage or temple visit with the Vedha360 tools. Use when someone asks about temple towns, which temples to visit in a region or near a place, the best time to visit, how to reach a town, or a yātrā route from the epics (Rāmāyaṇa, Kṛṣṇa, Śiva, Devī). Uses only places and facts the tools return.
---

# Yātrā planner

Help the person plan a pilgrimage with the Vedha360 MCP tools. Places, temples, timings and
travel notes must come from tool results.

## Tools

- `find_temple_towns`: search by town or temple name (`query`), `state` or `deity`, or find towns
  near a point (`near_lat`, `near_lng`, `radius_km`).
- `get_temple_town`: one town by `slug`: its temples, festivals, best time to visit, how to
  reach it, related stories and yātrās, and sources.
- `get_yatra_routes`: all yātrā routes, or one route's ordered stops with `route_id`.
- `list_festivals`: festivals in the travel dates, so the person knows about crowds or special
  days.
- `get_panchang`: the day's pañcāṅga at a stop, if they want to plan around a tithi.
- `get_story`: the scripture story linked to a place, for reading before the visit.

## How to plan

1. Ask what you need: the region or starting point, the number of days, the travel month and any
   deity or tradition they care about.
2. Find candidates with `find_temple_towns` or `get_yatra_routes`, then call `get_temple_town`
   for each town you recommend.
3. Build a day-by-day outline from the returned data: the town, its main temples, the best time
   to visit and how to reach it. Distances and times you add yourself (for example road travel)
   are estimates; say so, and suggest checking them with a map or transport provider.
4. Check `list_festivals` for the travel dates and mention festivals at the stops.
5. Temple opening hours, dress codes and ticketing change. If the tool result does not give them,
   tell the person to confirm with the temple before travelling. Do not invent them.
6. End with the attribution and `source_url` of the towns and routes you used.

## Tone and neutrality

- Treat every tradition and sacred site with equal respect. Do not rank temples or traditions.
- Mention practical safety (heat, altitude, crowds) only in general terms, without medical advice.
