---
name: london-cinema-showtimes
description: How to answer questions about films and screenings at London cinemas with the London Cinema tools (search_films, search_cinemas, film_showtimes, cinema_schedule, special_screenings). Use when someone asks what is on, where or when a film is showing, which cinemas are near a London place, what a London cinema is screening, or for screenings with accessibility needs such as subtitles or audio description. Covers choosing the tool, filling in dates, areas, chains and times of day, reading the results, and the limits of the data.
---

# London cinema showtimes

The London Cinema tools answer from a stored copy of London cinema listings published by Clusterflick (CC BY 4.0). It covers more than 500 London venues and is refreshed regularly, but it is not live. Every tool is read-only and safe to repeat. They do not sell, reserve or hold tickets.

## Choose the tool

| The person wants | Call |
|---|---|
| Where and when one film is showing | `film_showtimes` |
| What to see near a place, when no film is named | `film_showtimes` without `film` |
| Everything on at one cinema | `cinema_schedule` |
| Q&As, talks, previews, premieres, live scores, 35mm, 70mm, IMAX, or captioned, relaxed and other accessible screenings, across all films and venues | `special_screenings` |
| To check a film title, or which films match a vague name | `search_films` |
| Cinemas near a place or postcode (nearest first, with distance and films still on today), or a cinema's address or chain | `search_cinemas` |

- Call `film_showtimes` or `cinema_schedule` directly when the film or cinema is clear. They match titles and names loosely by themselves.
- Call `search_films` first when the title is vague ("the new Avengers", "that Wes Anderson film") or the first answer looks like the wrong film. Then call `film_showtimes` with the exact title from the results.
- Call `film_showtimes` without `film` when the person wants a recommendation or asks what is on in an area. Add `genre` if they said what kind. Use `search_cinemas` when they are choosing a cinema rather than a film.
- The tools only cover London. For another city, say so rather than calling them.

## Fill in the arguments

**Dates.** `date` is `YYYY-MM-DD` in London time. Work out "today", "tomorrow", "Saturday" and "this weekend" against the current date in London, not the person's own time zone. Leave `date` out for today. For "this weekend", call once for Saturday and once for Sunday.

**Time of day.** `period` is `morning` (before 12:00), `afternoon` (12:00 to 17:59), `evening` (18:00 or later) or `all`. "Tonight" and "after work" are `evening`, and "matinee" is usually `afternoon`.

**Area.** `area` (on `film_showtimes`) narrows the cinemas by place. It understands three kinds of value:
- **A neighbourhood or landmark**, such as `Islington`, `King's Cross`, `Soho`, `Brixton` or `Greenwich`. It matches cinemas with that name in their name or address, plus any cinema within about 1 km of them.
- **A postcode district**, such as `N1`, `WC2`, `W1` or `SW1A`. `N1` matches N1 and N1C, but not N10 or EN1.
- **`central London`, `West End` or `the City`**, which cover the central postcode districts.

Words like "near" and "London" are ignored, so `near Islington, London` works. `London` or `near me` on its own does not filter at all: ask the person where they are, or leave `area` out.

If the `message` says no venue matched the area, try a nearby neighbourhood or a postcode district instead. A neighbourhood with no cinema of its own, for example a residential street name, will not match.

**Special screenings.** `special_screenings` takes `occasions`, `formats` and `access`, each a comma-separated list. Any occasion or format listed matches, but a screening must have every `access` feature listed. `captioned` is for deaf and hard of hearing people; `subtitled` is usually a translation from another language, so do not swap them. It searches the next 7 days unless you give `date` or `dateTo`, and includes arts centres and other venues.

**Chain.** `chain` matches the chain or venue name, for example `Odeon`, `Vue`, `Cineworld`, `Picturehouse`, `Everyman` or `Curzon`.

**Other venues.** By default the tools only include cinemas, community cinemas and screening rooms. Set `includeOtherVenues: true` only when someone asks about pubs, galleries, clubs or other places that hold screenings, or when a known screening seems to be missing.

## Read the results

`film_showtimes` and `cinema_schedule` return a short text answer. On the single-area address (`/cinema/mcp`) they also return the same content as data:

- `days` holds up to 5 days from the requested date, so the person can look ahead. `cinemas` (for a film) or `films` (for a cinema) holds the requested date.
- Each showtime has `start` (24-hour London time), and may have `screen`, `soldOut`, `bookingUrl`, `formatLabels` and `accessibilityLabels`.
- `formatLabels` are presentation formats, such as `IMAX`, `35mm`, `70mm`, `3D`, `4DX`, `ScreenX` or `Dolby Cinema`.
- `accessibilityLabels` are `Audio description`, `Subtitled`, `Hard of hearing`, `Relaxed`, `Baby friendly` and `Dog friendly`. Only mention them when the cinema lists them. If a screening has none, that does not mean it is inaccessible.
- `occasionLabels` are events at that screening, such as `Q&A with Robert Petit`, `UK premiere` or `Preview`.
- `soldOut: true` means the listing showed it as sold out. Say so, and do not suggest booking it.
- Without `film`, `films` lists each film once with its genres, certificate, running time, nearest cinema and next times, leaving out screenings listed as sold out. They are in order of how many London cinemas show them (`londonCinemas`), which is not a rating.
- `message` explains an empty result, such as no film matching or no screenings on that date.
- `stale: true` means the stored listings are more than 18 hours old. Tell the person that times may have changed.
- `asOf` is when the listings were captured.

Answers are capped: at most 8 cinemas for a film, 8 films for a cinema, and 8 start times per cinema in each part of the day. A film showing at many cinemas will not list them all. If the person needs a particular place, narrow the search with `area` or `chain` rather than assuming a cinema is not showing it.

Only showtimes that have not started yet are returned.

## Answer well

- Lead with what the person asked for, such as the nearest or earliest suitable screening, rather than repeating the whole board.
- Name the cinema, the time and anything notable, such as format, subtitles or sold out.
- To let the person pick a time and book, call `show_board` once, last, with only the screenings you recommend. Then keep the text short.
- Always include the credit "Screening data from Clusterflick (CC BY 4.0)". Remind the person to confirm the time on the cinema's booking page before they travel.
- If nothing matches, say what you searched for and suggest a next step: another date, a wider area, no chain filter, or `search_films` to check the title.
- For a recommendation, pick two or three films that suit what the person said, and say why. The tools hold no reviews: make clear any opinion of a film is your own knowledge, not opendata.global's.
- Do not invent screenings, prices, seat availability or ratings. The tools do not return prices, trailers, reviews or synopses.

## Examples

- "Any director Q&As this week?" Call `special_screenings` with `occasions: "q&a"`.
- "Relaxed screenings near Brixton on Saturday?" Call `special_screenings` with `access: "relaxed"`, `area: "Brixton"` and Saturday's `date`.
- "Where can I see Dune: Part Three in IMAX this weekend?" Call `film_showtimes` for Saturday, then Sunday. Pick out showtimes whose `formatLabels` include `IMAX`.
- "Anything with subtitles at the Ritzy tonight?" Call `cinema_schedule` with `cinema: "Ritzy"` and `period: "evening"`. List showtimes whose `accessibilityLabels` include `Subtitled`.
- "What's a good cinema near Brixton?" Call `search_cinemas` with `Brixton`, then offer to show what's on at one of them.
- "Anything good on near Hackney tonight?" Call `film_showtimes` with `area: "Hackney"` and `period: "evening"`, and no `film`.
- "Is Dune: Part Three on near Islington tonight?" Call `film_showtimes` with `area: "Islington"` and `period: "evening"`.
