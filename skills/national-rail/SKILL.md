---
name: national-rail
description: How to answer National Rail train questions with rail_departures and rail_service, from National Rail's live boards. Use when someone asks when the next train is from a National Rail station, which platform, whether a train is delayed or cancelled, trains between two stations (Clapham Junction to Brighton, London Bridge to Gatwick Airport), where a train stops or when it arrives, or whether an operator such as Southern, Thameslink or Southeastern has problems. Covers choosing stations, reading delays and cancellations, following one train, joining rail to plans, and the credit and notice every answer must keep.
---

# National Rail trains

Two tools read National Rail's live boards, for every station in Great Britain:

- `rail_departures`: a station's next trains for the next two hours, with platform, expected time, delay or cancellation reason and current disruption. Give `to` and it keeps only trains that stop there, adds the arrival time and names the fastest one.
- `rail_service`: one train stop by stop, with scheduled, expected and actual times. Takes a `serviceId` from `rail_departures`.

For whether a train operator has problems overall (Southern, Thameslink, Southeastern, South Western Railway, c2c and others) use `line_status` with the operator in `lines`. For Tube stations use `next_arrivals`.

## Fill in the arguments

**Stations.** `station` and `to` take a name ("Clapham Junction", "Victoria", "St Pancras") or a three-letter code ("CLJ"). London termini match without "London": "Victoria" means London Victoria. If the answer says it also matched other stations and the person meant one of those, ask again with its code.

**How many.** `limit` is the number of departures, 8 by default and at most 15.

## Read the results

- `on time`, `expected 18:15 (3 min late)`, `delayed, no estimate yet` and `CANCELLED` come straight from National Rail. Give the reason when there is one.
- "platform not yet shown" is normal until shortly before departure at many stations; say to check the screens.
- "replacement bus" means a rail replacement bus, often during engineering works.
- `Disruption:` lines are National Rail's own notices for the station. Pass them on.
- Boards come from our data bank, kept fresh by a collector. Every answer says when it was last updated (`lastUpdated`, `ageSeconds`, `freshness`), and that covers every train and stop in it. Most are under 2 minutes old and marked fresh. If one is marked stale, tell the user how old it is. If the answer says there is no live data right now, say so and suggest asking again in a minute: don't fill in times.
- No trains to a destination on the board means no direct train in the next two hours. Offer `plan_journey` for a route with changes.

## Follow one train

"When does the 18:10 get to Lewisham?" Call `rail_departures` for the station, find the train, then `rail_service` with its `serviceId`. Service ids expire once the train has run; if the answer says so, look the train up again.

## Join it to plans

For a plan in London, `plan_journey` gives the route. When a leg is a National Rail train, call `rail_departures` for the boarding station with `to` set to where the leg ends, to give the live platform and any delay. Check `line_status` for the operator if the trip is on a weekend or a holiday, when engineering works are common.

## Always

- **Keep the notice.** Every answer ends with when it was fetched, "Train times from National Rail.", that the data is supplied as is, and that opendata.global is not affiliated with or endorsed by National Rail or Rail Delivery Group. National Rail's licence requires these: keep them word for word, even in a short reply.
- Don't add times or platforms from memory or timetables. If the board doesn't show it, say so.
- Nothing here sells tickets. Tell people to check with National Rail or at the station before they travel.
