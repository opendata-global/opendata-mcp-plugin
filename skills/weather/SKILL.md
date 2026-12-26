---
name: weather
description: How to answer weather questions for anywhere in the world with weather_forecast, from MET Norway. Use when someone asks about the weather, rain, wind, heat or cold in a place, whether to take a coat or umbrella, which day is best for something outdoors, or whether to walk, cycle or play outside, up to about 9 days ahead. Covers giving coordinates and a timezone outside London, choosing the day, reading hourly and 6-hour steps, matching the forecast to a plan, and what a forecast cannot say.
---

# Weather anywhere in the world

`weather_forecast` gives MET Norway's forecast for one point: temperature, feels-like, rain or snow, wind and cloud, about 9 days ahead. It is read-only.

## Fill in the arguments

**Place.**
- In London, `near` is enough: an area, a station or a postcode ("Hackney", "SE1 9SG"). When another tool has just given a venue, use the venue's postcode.
- Anywhere else, give `latitude`, `longitude` and `timezone` (an IANA name such as `Asia/Dubai`), with `near` as the name to show. Two decimals are enough.
- If the place could be more than one (Cambridge, Portland), ask which.

**When.** `date` is `YYYY-MM-DD` in that place's timezone.
- Now or the next few hours: leave out `date` and `days`. The answer covers the next 24 hours.
- One day: `date` alone. A weekend: Saturday's `date` and `days: 2`.
- Comparing days: one call with `days` up to 9.

## Read the results

- **Hourly steps** cover about the next two and a half days. After that each step is 6 hours, so don't give an hour-by-hour answer for next week.
- An hourly step gives the temperature at that time. A 6-hour step gives the lowest and highest in it, and all the rain in it.
- `0.4 mm` is an amount of rain or snow, not a chance. Never turn it into a percentage. Give a chance only when the answer has one.
- As a rough guide for one hour: under 0.5 mm is light, over 4 mm is heavy.
- Wind is in metres per second. For people who use mph, multiply by 2.24 (5 m/s is about 11 mph), and call it approximate.
- The structured result has the same steps, with more detail such as humidity and UV index. `symbolCode` is MET Norway's own code.
- Forecasts further ahead are less certain. Say so for anything beyond about 3 days.

## Join it to a plan

Match the step to the time the person will be outside, not to the whole day.

| The plan | Where the weather matters |
|---|---|
| An outdoor court, pitch, run or swim | The whole session. Dry and light wind, or suggest another slot or an indoor venue |
| A festival, market or open-air event | The hours they will be there |
| Cycling (`bike_availability`) or a long walk in a journey | The trip itself, each way |
| A film, show or indoor class | Only the walk and the trip home. One short line, or nothing if it is mild and dry |
| Choosing between days | Compare the same hours on each day |

- Check the plan first, then the weather once, for the venue. The start and the venue inside London rarely need a call each.
- Say what the weather means for the plan ("rain from about 18:00, so take a coat for the walk"). Don't change the plan because of it unless the person asks: offer the alternative.
- Listings do not always say whether a court or event is outdoors. If it isn't clear, say so.

## Limits

- **No warnings.** The forecast does not include official severe weather warnings, and an ordinary forecast does not mean there are none. If wind, snow, heat or heavy rain could put someone at risk, tell them to check the national weather service (in the UK, the Met Office).
- No past weather, pollen, air quality, tides or flood alerts.
- If it says the forecast is not available, say so. Don't fill in the weather from memory.

## Always

- Keep the MET Norway credit line as given. The licence requires it.
- Every answer says when MET Norway last updated the forecast. It counts as fresh for 12 hours; if it is marked stale, say how old it is.

## Examples

- "Will it rain in Hackney at 6 tonight?" Call with `near: "Hackney"` and read the 18:00 step.
- "What's the weather in Dubai this weekend?" `near: "Dubai"`, `latitude: 25.2`, `longitude: 55.27`, `timezone: "Asia/Dubai"`, Saturday's `date` and `days: 2`.
- "Tennis near SE1 on Saturday morning, if it's dry." `sports_sessions` for the slots, then `weather_forecast` for the venue's postcode and that `date`. Offer the driest slots.
