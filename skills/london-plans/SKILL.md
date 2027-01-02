---
name: london-plans
description: How to answer London questions that need more than one opendata.global feed, by chaining the tools. Covers a film, gig, show, class, swim, court or meal plus live TfL travel there and back; doing two things in one evening; fitting an activity around work or a last train; step-free journeys around lift outages; avoiding busy stations; checking the weather for the time outside; and what to do when a feed has no data. Use when someone wants to go somewhere in London and needs a time, a place and a route, for example "a film in Brixton tonight and the train home", "a comedy show in Soho on Saturday and how to get there", "a swim after work near Old Street", "badminton Saturday morning and how to get there", or "halal dinner near the cinema after the film".
---

# Answering London questions across feeds

Several feeds, one endpoint. Each tool answers on its own; the value is in chaining them so the person gets one plan with times, places and the route.

| Feed | Tools | Gives you | Hand on to the next step |
|---|---|---|---|
| Cinema (Clusterflick, CC BY 4.0) | `film_showtimes`, `cinema_schedule`, `search_films`, `search_cinemas` | Films, start times, running time, booking links | Cinema postcode, start, end (start + running time) |
| Sport sessions (OpenActive, CC BY 4.0) | `sports_sessions` | Classes and court, pitch or lane slots: time, price, spaces left, booking link | Venue postcode, start, end |
| Sport venues (Overture, OpenActive and others) | `search_sports_venues`, `sports_venue_details` | Gyms, studios, pools, courts near a place; booking system; website | Venue id (for `sports_sessions`), postcode |
| Events (Skiddle) | `search_events` | Gigs, theatre, comedy, club nights, festivals, seasonal and family events: date, time, price, ticket link | Venue postcode, start |
| Weather (MET Norway, CC BY 4.0) | `weather_forecast` | Rain, temperature, wind and cloud by the hour for the venue | Whether to change the slot, the day or how to travel |
| Prayer times (calculated by opendata.global) | `prayer_times` | Each prayer, the next one, and Ramadan suhoor and iftar times, for London and the UAE | When to start, break or end the plan. Pass on its note to follow the mosque's timetable |
| Halal food (FSA, Overture, Foursquare, OpenStreetMap) | `search_halal_places`, `halal_place_details` | Restaurants, takeaways and shops near a place, hygiene rating, why listed | Postcode |
| Transport (TfL Open Data, live) | `plan_journey`, `line_status`, `next_arrivals`, `bike_availability` | Journeys with times and fares, disruption, live departures, bikes | Times to leave and arrive, stations used |
| National Rail (National Rail, live) | `rail_departures`, `rail_service` | A station's next trains with platform, delays and cancellations; trains to one station and the fastest; every stop one train makes | Platform, live departure and arrival times |
| Roads (TfL Open Data, live) | `road_closures`, `road_disruptions` | Closed roads, bridges and tunnels now or on a day ahead; all roadworks and incidents, by road, borough or place | Whether to change the route when driving, cycling or taking a taxi |
| Station conditions (TfL Open Data, live) | `station_crowding`, `lift_outages` | How busy a Tube station is now and its quiet times; lifts out of service and the step-free alternative | Whether to shift the time or the station |

## One call first: `plan_outing`

For something to do plus travel, the trip home or halal food, use `plan_outing`. It compares the day's films, events or classes, pairs the food, checks live travel both ways and returns one timed plan with up to two alternatives. It also gives the forecast near the venue for the trips there and home, up to about 9 days ahead: mention it when it changes what to wear or how to travel. Pass every constraint the person gave (`from`, `area`, `date`, `freeFrom`, `startAfter`, `homeBy`, `halalFood`).

Give its plan as it stands, with its credits, links, "Changed" and "Travel warning" lines. Use the chain below for what it doesn't cover: step-free routes, crowding, court or pitch slots, two activities in one day, or a venue the person has already chosen.

## The basic chain

1. **Start point.** Know where the person is starting from (station, postcode or neighbourhood). If they haven't said, ask once.
2. **Activity.** Call the activity tool. Pick the option from its answer, never from memory.
3. **There.** `plan_journey` from the start to the venue's **postcode**, `time` = 10 to 15 minutes before the start, `timeIs: "arriving"`, `date` if not today.
4. **Back.** Work out the end (session end, or film start + running time) and call `plan_journey` from the venue's postcode to home, departing after the end.
5. **Check the lines.** If the journey uses the Tube or rail, `line_status` for those lines (name a train operator such as Southern for National Rail).
   - If a leg is a National Rail train, `rail_departures` for the boarding station with `to` set to where the leg ends, for the live platform and delay.
   - If the person mentions a wheelchair, a buggy, heavy luggage or step-free access, call `lift_outages` for each station where they board, change or leave.
   - If they want to avoid crowds or the trip is near a peak, call `station_crowding` for the busiest station on the route.
6. **Check the weather when it matters.** For an outdoor activity, cycling or a long walk, call `weather_forecast` once with the venue's postcode in `near` and the `date`, and read the hours they will be outside.
7. **Answer as one plan:** leave at, arrive at, the activity with its booking link, and the options home.

Pass postcodes, not venue names, to `plan_journey`: they always resolve. Times are London time. Turn "tonight", "Saturday" or "after work" into a date (YYYY-MM-DD) and times (HH:MM) before calling.

## Patterns

**Film and the way home.** "I'm at Old Street, a film in Brixton tonight and the train back."
`search_cinemas` (Brixton) → `cinema_schedule` (the cinema, `period: evening`) → `plan_journey` there (arriving) → `plan_journey` back after start + running time.

**A class or swim at a time.** "Yoga near Brixton tonight after 6, from Victoria."
`sports_sessions` (`near: Brixton`, `activity: yoga`, `after: 18:00`) → `plan_journey` Victoria → session postcode (arriving) → and back if asked.
If it says nothing is published: `search_sports_venues` (`near`, `activity`) and give the nearest venues with their booking system and website; say their times aren't published openly.

**Courts and pitches.** "Badminton Saturday morning near SE1."
`sports_sessions` (`near: SE1`, `activity: badminton`, `kind: facility`, `date`, `before: 12:00`). Spaces left of 0 means full: offer the next free slot.

**At one venue.** "What's on at Brixton Rec tomorrow?"
`search_sports_venues` or `sports_venue_details` for the id → `sports_sessions` (`venue: <id>`, `date`).

**A gig or show.** "Comedy in Soho on Saturday, from Stratford."
`search_events` (`near: Soho`, `category: comedy`, `date`: Saturday) → `plan_journey` Stratford → venue postcode (arriving 15 to 20 minutes before the start) → and back after it ends (most shows run 2 to 3 hours: say it's an estimate).

**Two things in one evening.** "A film in Soho, then halal food nearby, then home to Ilford."
`film_showtimes` or `cinema_schedule` → `search_halal_places` (`near: cinema postcode`, `kind: eat`) → `plan_journey` from the restaurant's postcode home, after the meal. Leave about an hour for eating.

**Around work or a fixed time.** "Something after I finish at 18:00 at Canary Wharf."
Search near where they will be, starting after they can get there: `sports_sessions` or `cinema_schedule` with `after` = finish time + the travel time from `plan_journey`.

**Late finish.** If the return journey leaves after about 23:30, show the options `plan_journey` gives (Night Tube on Fridays and Saturdays, night buses) and say the last one clearly. Check `line_status` for weekend closures.

**On the move.** "When's my next train from Brixton?" → `next_arrivals` for the Tube, `rail_departures` for National Rail stations ("next train from Clapham Junction to Victoria" → `rail_departures` with `to`). "Can I get a bike near Waterloo?" → `bike_availability`.

**Step-free trip.** "I use a wheelchair: Stratford to a film at the Barbican tonight."
Film tool → `plan_journey` there → `lift_outages` for each station in the journey's legs. If a lift is out, follow TfL's suggested alternative, or re-plan from a different station, and say why. Give the step-free help line it returns.

**Outdoors, if it stays dry.** "Tennis near SE1 on Saturday, only if it's dry."
`sports_sessions` (`near: SE1`, `activity: tennis`, `date`) → `weather_forecast` (`near: venue postcode`, same `date`) → offer the slots in the driest hours. If none is dry, say so and offer another day or an indoor court.

**Cycle or not.** "Should I get a bike home from Waterloo at 6?"
`weather_forecast` (`near: Waterloo`) for 18:00 → `bike_availability` if it looks fine, or `plan_journey` if it is wet or windy. Give both and let the person choose.

**Dodge the crowds.** "Is Bank busy? I want to go when it's quieter."
`station_crowding` (`station: Bank`). If it's busy, give the quietest time in the next 3 hours, or a nearby station on the same line, and check that one too. For a plan on another day, pass `day` (Mon to Sun) to get the usual pattern.

**Before an event.** "Film at Leicester Square at 19:30: when should I leave, and will the station be packed?"
Cinema tool → `plan_journey` (arriving) → `station_crowding` for the arrival station at that time. Suggest leaving earlier or using a nearby station if it will be very busy.

## When a feed has gaps

- **No session times:** most boutique studios and private chains (PureGym, Virgin Active, Third Space and others) don't publish them. Give the venue, its booking system and website from `search_sports_venues`, and say times are on their own site or app.
- **Members only:** premium chains are mostly members-only; say so rather than suggesting a class someone can't book.
- **No match:** say what you searched (place, radius, date) and offer to widen the radius or change the time.
- **Events:** listings are ticketed events only. Free events and most Christmas markets are missing; say so rather than inventing one.
- **Halal:** listings come from open records, not certification bodies. Don't call a place certified. OpenStreetMap's places come as a second list with its own credit: a place can be in both, so mention it once. A place in neither may still be halal.
- **Crowding:** covers Tube stations and some Elizabeth line stations only. Busyness is relative to that station's own busiest time, so "quiet" at Bank is not the same crowd as "quiet" at a small station. If there's no live reading, use the usual pattern and say so.
- **Weather:** a forecast, not an official warning. `plan_outing` gives it for the hours of the two trips only, and leaves it out when no forecast is available: don't guess it. For an outdoor activity, call `weather_forecast` for the hours in between. Rain is given in mm, so don't quote a percentage chance the answer doesn't give.
- **National Rail:** boards cover the next two hours. No direct train to a destination means none on the board; offer `plan_journey` for a route with changes.
- **Lifts:** no outage listed means none reported, not a guarantee. For a step-free journey, suggest calling the help line before travelling.

## Always

- Every answer starts with "Last updated:" for each source it used, and whether it is fresh or stale. A record carries its own `lastUpdated` and `freshness` only when they differ from the answer's. Live transport counts as fresh for 2 minutes, events from Skiddle for 12 hours, cinema listings for a day, venues for a week. If anything is marked stale, tell the person how old it is.
- Keep every tool's source credit and its booking links as given.
- Nothing here books tickets, classes or tables, or buys travel: send people to the link, and tell them to confirm times before they travel.
