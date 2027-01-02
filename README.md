# opendata.global

Open data for AI assistants, joined into one answer. London is the first region.

Ask where a film is showing tonight, what's on this weekend, or for a gym, pool, class or halal restaurant near you, and get live journeys there and back. You can also check what renting costs in any part of London and find areas within your budget and commute, count UK companies by town and industry, get the weather forecast for anywhere in London, and see prayer times and Ramadan timetables for London and the UAE. For example: "I'm at Old Street, find me a film in Brixton tonight and the train home."

## What it includes

- A connection to the public, read-only MCP server at `https://mcp.opendata.global/mcp`. It needs no account or key.
- Skills for London cinema showtimes, London events, National Rail trains, weather, and planning an outing that combines an activity with travel.

## Install

- **Any assistant that takes an MCP server:** add `https://mcp.opendata.global/mcp` as a remote (streamable HTTP) server with no sign-in.
- **Claude Code:** run `/plugin marketplace add opendata-global/opendata-mcp-plugin`, then `/plugin install opendata-global@opendata-global`.

There is nothing to configure. [TOOLS.md](TOOLS.md) describes every tool and its inputs.

## Good to know

- It covers London only for now, except National Rail departures, which cover every station in Great Britain, company counts, which cover the whole UK, and prayer times, which also cover the UAE.
- Company counts are totals and never name a company. They cover companies still on the register, by the town of the registered office.
- Rents are official figures for areas, from the Office for National Statistics. They are not homes to let.
- Prayer times are calculated by opendata.global, not copied from a mosque or authority. Follow your mosque's or the official timetable, above all for fasting.
- Weather is a forecast from MET Norway. It does not include official severe weather warnings.
- It does not sell tickets or take bookings. Answers link to the venue's or ticket seller's own page.
- Halal listings come from open data and are not certification.
- Cinema times are a stored copy, refreshed regularly. Transport is live. Check before you travel.

Data comes from Clusterflick (CC BY 4.0), TfL Open Data, National Rail, Overture Maps, Foursquare OS Places (Apache 2.0, [full notice](https://opendata.global/credits)), OpenActive, the Food Standards Agency, © OpenStreetMap contributors (ODbL), Skiddle, Companies House and the Office for National Statistics (Open Government Licence v3.0) and MET Norway (CC BY 4.0). opendata.global is not affiliated with or endorsed by TfL, National Rail or Rail Delivery Group.

The MIT licence covers the files in this repository. The data the server returns stays under each provider's own terms.

[Support](https://opendata.global/support) · [Privacy policy](https://opendata.global/privacy) · [Terms](https://opendata.global/terms)

This repository is generated. Changes made here are overwritten by the next release, so please report problems through [support](https://opendata.global/support).
