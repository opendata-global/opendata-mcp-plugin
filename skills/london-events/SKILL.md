---
name: london-events
description: How to answer "what's on in London" questions with search_events, from Skiddle listings. Use when someone asks for gigs, concerts, theatre or pantomime, comedy, club nights, festivals, exhibitions, family days out, Christmas or seasonal events, food and drink events or workshops in London, on a date, tonight or this weekend, near a place. Covers filling in dates, places, categories and keywords, reading the results, joining them to TfL journeys, and the limits of the data.
---

# What's on in London

`search_events` lists London events from Skiddle, from a London snapshot refreshed every 6 hours. Each event comes with its date and time, venue, postcode, price and Skiddle's own ticket link. It is read-only and does not sell or reserve tickets.

## Fill in the arguments

**Dates.** `date` is the first day, `YYYY-MM-DD` in London time; leave it out for today. `days` is how many days to cover (default 1, at most 31).
- "Tonight" or "today": leave both out.
- "This weekend": Saturday's date and `days: 2`.
- "Over Christmas" or "next week": the first day and `days: 7`.

**Time of day.** `startAfter` and `startBefore` (`HH:MM`) keep only events starting then. For "in the evening" use `startAfter: "17:00"`: Skiddle gives one performance of a show each day, usually the matinee, so the answer names shows that may also have an evening one. Say so, and never guess the evening time.

**Place.** `near` takes a London area ("Soho", "Shoreditch"), a station ("King's Cross"), a postcode district ("SE1") or `lat,lon`. Leave it out for all of London (a 10-mile radius around the centre). Around a place the radius is 2 miles; widen it with `radiusMiles` (up to 20) if little comes back.

**Kind of event.** `category` is one of `music`, `nightlife`, `theatre`, `comedy`, `arts`, `family`, `sport`, `festivals`, `seasonal`, `food`, `experiences` or `workshops`. Pantomimes and Christmas shows are mostly under `seasonal` or `theatre`. For musicals put `musical` in `keyword`: the listings only say theatre, so opendata.global picks them out, and the answer says so.

**Words.** `keyword` matches an artist, show or theme: "Taylor Swift", "jazz", "Cinderella", "christmas". Use it instead of a category when the person names something specific.

## Read the results

- Events are sorted by start time. Something that runs for weeks (a winter fair, an exhibition) shows its run ("Sat 5 Dec to Thu 31 Dec") and sorts by the first day asked about.
- `CANCELLED:` or `RESCHEDULED:` before a name comes from the source: say so, and don't suggest that event.
- Prices are what the source lists, often a range. Say "from" prices as given; don't add booking fees or guess.

## Join it to travel

Each event has a venue postcode. For "a gig in Camden tonight and how do I get there", call `search_events`, pick the event with the person, then `plan_journey` to the postcode with `timeIs: "arriving"` 15 to 20 minutes before the start (doors often open earlier). For the way back, ask or estimate the end (most gigs and shows run 2 to 3 hours) and plan the return after it.

For an open-air event (a festival, a market, a light trail), call `weather_forecast` with the venue's postcode in `near` and the event's `date`, and read the hours the person will be there. For an indoor show it only matters for the walk.

## Limits of the data

- **Ticketed events only.** Free events, most Christmas markets, community fairs and many pub gigs are not in the listings. If someone asks for one and nothing comes back, say the listings cover ticketed events and suggest the organiser's own site; don't invent events.
- **Coverage.** Skiddle is strongest for theatre, club nights and comedy; some big concerts, arena shows and sport may be missing. If the listings are unavailable, the answer says so; carry that on to the person.
- **Times and prices change.** Tell people to check the ticket page before they go.

## Always

- Keep the credit line ("Event listings from Skiddle.") and the ticket links exactly as given. Skiddle's terms forbid changing its links.
- Nothing here books tickets: send people to the ticket link.
- The listings refresh every 6 hours, and each answer says when they were last updated.
