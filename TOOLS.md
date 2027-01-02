# Tools

The opendata.global MCP server at `https://mcp.opendata.global/mcp` has 31 tools. All of them are read-only: none books, buys, sends or stores anything for the user, and none is a sensitive write. No sign-in, key or scope is needed.

- **Output:** a text answer with its sources and when the data was last updated. Most tools also return the same data in a structured form, and some show a board.
- **Errors:** a tool that cannot answer returns `isError: true` with a sentence saying why. Try live data again after a short wait.
- **Rate limits:** requests are limited per minute for each IP address. Past the limit the server returns HTTP 429 with `Retry-After`.

## Search films (`search_films`)

**Read.** Changes nothing.

Use this when the user names a film and you need its exact title or whether London cinemas are showing it, or asks for a kind of film such as horror. Films only: for musicals, plays and other stage shows use search_events. Resolves the title against the stored Clusterflick London snapshot. Returns the title, certificate, runtime when Clusterflick has it, genres, and whether the film is showing in the stored window.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `query` | string | yes | Film title or fragment, for example Avengers: Doomsday, or a genre, for example horror or for kids. |
| `includeOtherVenues` | boolean | no | Include pubs, galleries and other non-cinema Clusterflick venues. Default false. |

## Find cinemas (`search_cinemas`)

**Read.** Changes nothing.

Use this when the user asks which cinemas are in or near a London neighbourhood, station, landmark or postcode (for example cinemas near Brixton, in Soho or around SE1), or looks up a cinema or chain by name. For a place it lists the nearest cinemas within 5 km, closest first, with distance, chain, address, website and how many films each still has on today. For a name or chain it lists matching cinemas. Uses the stored Clusterflick London snapshot; London only.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `query` | string | yes | A London place or postcode (Brixton, King's Cross, SE1), or a cinema or chain name (Prince Charles Cinema, Curzon). |
| `includeOtherVenues` | boolean | no | Include pubs, galleries and other non-cinema Clusterflick venues. Default false. |

## Film showtimes (`film_showtimes`)

**Read.** Changes nothing.

Use this when the user asks where or when a film is showing at London cinemas, or wants a film recommendation or what's on at the cinema near a place without naming a film ('anything good on near Hackney tonight?'): leave film out for that. Films only: do not use it for musicals, plays, concerts or other live shows (Hamilton, The Lion King on stage); use search_events for those. Gives showtimes for one film on a date from the stored Clusterflick London snapshot. Without film, lists the films near the area that are not listed as sold out, each with genres, certificate, running time, nearest cinema and next times. Optional genre, area, chain and period filters: morning, afternoon, evening or all. Returns cinema booking links. Data is a stored snapshot, not a live cinema refresh.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `film` | string | no | Film title, for example Avengers: Doomsday. Leave it out when the user has not named a film. |
| `genre` | string | no | Only without film, one of: family, horror, romantic comedy, comedy, action, thriller, science fiction, romance, documentary, drama, animation, fantasy, western, musical, crime, war, adventure, mystery, biopic, superhero, Christmas. |
| `date` | string | no | London date as YYYY-MM-DD. Defaults to today in Europe/London. |
| `area` | string | no | Optional London area: a neighbourhood or landmark (Islington, King's Cross, Soho), a postcode district (N1, WC2, SW1A), or central London / West End / the City. Neighbourhoods include cinemas within about 1 km. |
| `chain` | string | no | Optional chain filter, for example Odeon or Vue. |
| `period` | string | no | Optional time of day. One of: morning, afternoon, evening, all. |
| `includeOtherVenues` | boolean | no | Include non-cinema Clusterflick venues. Default false. |

## Cinema schedule (`cinema_schedule`)

**Read.** Changes nothing.

Use this when the user asks what is on at a particular London cinema. For theatres and other live venues use search_events. Gives one cinema's programme for a date from the stored Clusterflick London snapshot. Optional period filter: morning, afternoon, evening or all. Returns screening booking links. Data is a stored snapshot, not a live cinema refresh.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `cinema` | string | yes | Cinema name, for example ODEON Luxe Haymarket. |
| `date` | string | no | London date as YYYY-MM-DD. Defaults to today in Europe/London. |
| `period` | string | no | Optional time of day. One of: morning, afternoon, evening, all. |
| `includeOtherVenues` | boolean | no | Include non-cinema Clusterflick venues. Default false. |

## Special screenings (`special_screenings`)

**Read.** Changes nothing.

Use this when the user asks for film screenings by what makes them special rather than by one film or cinema: Q&As and director talks, previews and premieres, live scores, formats such as 35mm, 70mm, IMAX or 3D, or accessible screenings (captioned, relaxed, audio described, baby friendly). Searches every film and London venue in the stored Clusterflick London snapshot, for the next 7 days unless dates are given, and returns each screening's venue, time, named guests and booking link. With no filters it lists every Q&A, talk, premiere, preview and live score. Data is a stored snapshot, not a live cinema refresh.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `occasions` | string | no | One or more, separated by commas; any of them matches: q&a, intro, in conversation, panel, guest appearance, guests, live score, premiere, preview. "guests" is every kind of talk or appearance. |
| `formats` | string | no | One or more, separated by commas; any of them matches: film, 70mm, imax 70mm, 35mm, 16mm, imax, 4dx, screenx, dolby cinema, 3d, vhs, laserdisc, nitrate. "film" is any film print. |
| `access` | string | no | One or more, separated by commas; a screening must have all of them: audio description, captioned, subtitled, relaxed, baby friendly, dog friendly. "captioned" is for deaf and hard of hearing people; "subtitled" is usually a translation from another language. |
| `guest` | string | no | Someone appearing in person: a full name or a surname. |
| `film` | string | no | Only this film: its title or words from it. |
| `date` | string | no | First London date as YYYY-MM-DD. Alone, it searches that day only. Defaults to today. |
| `dateTo` | string | no | Last London date as YYYY-MM-DD. Defaults to 6 days from today when no date is given. |
| `area` | string | no | Optional London area: a neighbourhood or landmark, a postcode district (N1, WC2), or central London / West End / the City. |
| `chain` | string | no | Optional chain or cinema name, for example Curzon or BFI. |
| `period` | string | no | Optional time of day. One of: morning, afternoon, evening, all. |
| `cinemasOnly` | boolean | no | Leave out arts centres, pubs, galleries and other venues that are not cinemas. Default false. |

## Find sport and fitness venues (`search_sports_venues`)

**Read.** Changes nothing.

Use this when the user asks for gyms, yoga or pilates studios, swimming pools, leisure centres, tennis or padel courts, climbing walls, martial arts or dance studios and other sport and fitness venues in London. Give a place (postcode such as E2 or SW9 0AB, or a neighbourhood such as Brixton) to list the nearest venues, closest first, with distance. Filter by activity, venue name, chain (PureGym, Better, Third Space) or booking system (Mindbody, Glofox). London only.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `near` | string | no | A London postcode, postcode district or neighbourhood, for example Shoreditch, E2 or SW9 0AB. |
| `activity` | string | no | Optional activity, for example gym, yoga, pilates, swimming, tennis, padel, climbing, boxing. |
| `name` | string | no | Optional venue name or part of it. |
| `chain` | string | no | Optional chain, for example PureGym, The Gym Group, Better, Everyone Active. |
| `bookingSystem` | string | no | Optional booking system, for example Mindbody, Glofox, TeamUp, ClubSpark. |
| `radiusKm` | number | no | Search radius around the place in km. Default 2, maximum 10. |
| `limit` | integer | no | How many venues to return. Default 10, maximum 25. |

## Find class and session times (`sports_sessions`)

**Read.** Changes nothing.

Use this when the user wants a class, swim, court or pitch at a time: "a yoga class near Brixton tonight", "badminton courts free Saturday morning", "swimming at Brixton Rec after 6". Lists upcoming sessions soonest first with start and end time, price, spaces left, the venue's postcode and a booking link, for the next 14 days. Give a place (postcode or neighbourhood) or a venue (id or name from search_sports_venues), plus optional activity, date and time window. Covers venues that publish through OpenActive, mostly leisure centres and council venues. When none does (most padel courts and private clubs), it names the nearest venues to book with directly. London only.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `near` | string | no | A London postcode, postcode district or neighbourhood, for example Brixton, SE1 or E2 0AB. |
| `venue` | string | no | A venue id from search_sports_venues, or a venue name. Use instead of near. |
| `activity` | string | no | Optional activity or class, for example yoga, swimming, spin, badminton, pilates, football. |
| `date` | string | no | Date as YYYY-MM-DD in London. Default today. |
| `after` | string | no | Optional earliest start, HH:MM London time, for example 18:00. |
| `before` | string | no | Optional latest start, HH:MM London time. |
| `kind` | string | no | class for led sessions, facility for court, pitch, lane or hall bookings. Default any. One of: class, facility, any. |
| `includeFull` | boolean | no | Include sessions with no spaces left. Default false. |
| `radiusKm` | number | no | Search radius around the place in km. Default 3, maximum 10. |
| `limit` | integer | no | How many sessions to return. Default 15, maximum 40. |

## Sport venue details (`sports_venue_details`)

**Read.** Changes nothing.

Details for one London sport or fitness venue: categories, address postcode, phone, website, chain, the booking systems it uses and which open data sources list it. Pass the id from search_sports_venues, or a venue name.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `venue` | string | yes | Venue id from search_sports_venues, or the venue's name. |

## Find halal food (`search_halal_places`)

**Read.** Changes nothing.

Use this when the user asks for halal restaurants, takeaways, caterers, butchers or grocers in London. Give a place (postcode such as E1 or E1 6AN, or a neighbourhood such as Whitechapel) to list the nearest, closest first, with distance and FSA hygiene rating. kind: eat (restaurants, takeaways, caterers; default), shop (butchers, grocers, supermarkets) or any. Each result says which source calls it halal; this is not certification. OpenStreetMap's places come as a second list, without hygiene ratings. London only.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `near` | string | no | A London postcode, postcode district or neighbourhood, for example Whitechapel, E1 or E1 6AN. |
| `kind` | string | no | eat (default), shop or any. One of: eat, shop, any. |
| `name` | string | no | Optional name or part of it, for example Sahara Grill or Shahs Halal Food. Apostrophes are optional. |
| `radiusKm` | number | no | Search radius in km. Default 2, maximum 10. |
| `limit` | integer | no | How many places to return. Default 10, maximum 25. |

## Halal place details (`halal_place_details`)

**Read.** Changes nothing.

One London halal food place: address, type, FSA hygiene rating and date, website, and each source's halal claim with its reason. Pass the id from search_halal_places, or a name.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `place` | string | yes | Place id from search_halal_places, or its name. |

## London line status (`line_status`)

**Read.** Changes nothing. Live data, so the same call can give a different answer later.

Use this when the user asks if a London Tube, Elizabeth line, DLR, Overground or tram line is running, about delays, closures, strikes or engineering works, or whether a National Rail operator such as Southern, Thameslink, Southeastern, South Western Railway or c2c has problems (name it in lines). Returns TfL's live status for each line or operator with the reason for any disruption. Leave lines empty for all TfL lines. For delays to particular trains or at a National Rail station use rail_departures. Give date for a later day (Christmas Day, this weekend) to get the closures TfL has planned. Live TfL data.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `lines` | string | no | Optional line or train operator names, comma separated, for example Central, Elizabeth line or Southern. |
| `date` | string | no | Optional date YYYY-MM-DD for planned closures on a later day. Default now. |

## Next trains at a station (`next_arrivals`)

**Read.** Changes nothing. Live data, so the same call can give a different answer later.

Use this when the user asks when the next train is, or for live departures at a London Tube, Elizabeth line, DLR, Overground or tram station. Returns live countdowns grouped by line and platform with destinations, after any TfL notice that the station is closed or exit only. Live TfL data, not a timetable. For National Rail trains (Southern, Thameslink, Southeastern and other operators, or stations outside London) use rail_departures.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `station` | string | yes | Station name, for example Old Street, King's Cross St. Pancras or Canary Wharf. |
| `line` | string | no | Optional line to filter by, for example Northern. |
| `limit` | integer | no | Trains per platform. Default 3, maximum 6. |

## Plan a London journey (`plan_journey`)

**Read.** Changes nothing. Live data, so the same call can give a different answer later.

Use this when the user asks how to get from one place in London to another by public transport, or how long it takes. Accepts station names, areas such as Soho, landmarks, postcodes or 'lat,lon'. Returns up to three live options with times, lines, changes, walking and pay-as-you-go fare, including current disruptions. Optional time (HH:MM) with timeIs departing or arriving, and date (YYYY-MM-DD). With timeIs arriving it says whether the user can still make it and when to leave (use it for 'will I make the 9pm film'). modes limits the journey, for example 'bus' for 'which bus should I take'; bus legs leaving within 30 minutes include live countdowns at the boarding stop, and opendata.global's estimate of the arrival on that bus. Times are TfL's plan: when an estimate is given, tell the user that instead. A vague place name gets the best match, and the answer lists the other places it could be with coordinates: pick another if it fits the question better, and tell the user which was used.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `from` | string | yes | Start: a station, area, landmark, postcode or 'lat,lon'. |
| `to` | string | yes | Destination: a station, area, landmark, postcode or 'lat,lon'. |
| `time` | string | no | Optional London time HH:MM. |
| `timeIs` | string | no | Whether time is when to leave (default) or arrive. One of: departing, arriving. |
| `date` | string | no | Optional date YYYY-MM-DD. Default today. |
| `modes` | string | no | Optional modes to use, comma separated: bus, tube, dlr, overground, elizabeth line, tram, rail. Default all. |

## How busy is a station (`station_crowding`)

**Read.** Changes nothing. Live data, so the same call can give a different answer later.

Use this when the user asks how busy or crowded a London Tube station is, whether it is quiet, or the best time to travel to avoid crowds. Returns live busyness compared with the usual for this time, the usual morning and evening peaks, and the quietest and busiest times in the next 3 hours. Leave station out for which major stations are busiest right now. Optional day (Mon to Sun) for the typical pattern on another day. Live TfL crowding data; Tube stations only.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `station` | string | no | Station name, for example Bank or Oxford Circus. Leave out for the busiest stations now. |
| `day` | string | no | Optional weekday, for example Fri, for the usual pattern that day. |

## Lift outages and step-free access (`lift_outages`)

**Read.** Changes nothing. Live data, so the same call can give a different answer later.

Use this when the user asks about step-free access, wheelchair access, lifts out of service, or travelling with a buggy or luggage at a London station. Returns live lift outages from TfL with the step-free alternative. Give a station to check one, or leave it empty for the whole network.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `station` | string | no | Optional station name, for example Liverpool Street. |

## Past London line disruptions (`disruption_history`)

**Read.** Changes nothing. Live data, so the same call can give a different answer later.

Use this when the user asks about past problems on London Tube, Elizabeth line, DLR, Overground or tram lines: when a line was last disrupted, what happened on a past day, how often a line has delays, how long they last, or which line is most or least reliable. Also for when a station was closed or exit only, and for how long its lift has been out or how often it breaks. Give line, or station for its closures and lifts, or neither to compare every line. Answers come from opendata.global's own recording of TfL's status, checked every minute, and say when recording began: tell the user that. For what is happening now use line_status or lift_outages.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `line` | string | no | Optional line name, for example Central, or several separated by commas. Leave out to compare all lines. |
| `station` | string | no | Optional station name, for its closures and lift outages, for example Green Park. |
| `date` | string | no | Optional past date YYYY-MM-DD, for what happened that day. |
| `days` | integer | no | How far back to count. Default 28. One of: 7, 28, 90. |

## London road closures (`road_closures`)

**Read.** Changes nothing. Live data, so the same call can give a different answer later.

Use this when the user asks which roads, bridges or tunnels are closed in London, now or on a day ahead: 'is Westminster Bridge closed?', 'road closures near Camden this Saturday', 'is the Blackwall Tunnel shut tonight?'. Give near for one road, bridge, tunnel, borough, station or area, or leave it out for the whole of London. Give date for a later day. Returns each closure from TfL with the street, direction, reason, start and end times, advice and later dates if it repeats. The structured result has the closed stretch as GeoJSON lines where TfL draws one, for maps and simulations. Live TfL data for main roads and larger works, so finding none does not mean a road is open. For roadworks and lane closures use road_disruptions.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `near` | string | no | Optional road, bridge, tunnel, borough, station, area or 'lat,lon', for example Westminster Bridge, A40 or Camden. |
| `date` | string | no | Optional date YYYY-MM-DD, today or later, for closures planned that day. Default now. |
| `limit` | integer | no | How many to list. Default 10, maximum 25. |

## London roadworks and traffic incidents (`road_disruptions`)

**Read.** Changes nothing. Live data, so the same call can give a different answer later.

Use this when the user asks about roadworks, lane closures, traffic incidents or what is holding up a road in London, for driving, cycling, a taxi or a delivery. Give near to check one road (A40, Putney High Street), borough, station or area, or leave it out for the whole of London. Returns TfL's live description of each one with its severity, dates, advice and any closed street and direction. It covers main roads and larger works, not every local roadwork, so finding none does not mean a road is clear. For closed roads only, or a day ahead, use road_closures. For Tube and train lines use line_status.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `near` | string | no | Optional road number or name, borough, station, area or 'lat,lon', for example A40, Putney High Street or Camden. |
| `limit` | integer | no | How many to list. Default 10, maximum 25. |

## Live London bus arrivals (`bus_arrivals`)

**Read.** Changes nothing. Live data, so the same call can give a different answer later.

Use this when the user asks when the next bus is, about bus times or countdowns, or which buses stop near a place in London. Give the stop name on the flag, a street, postcode, station or area, a stop's NaPTAN id from an earlier answer, or 'lat,lon'. If the route does not stop there, the answer says so and gives that route's nearest stops. Returns each matching stop (letter, direction, routes) with live countdowns. Optional route filters to one bus route. Live TfL data, not a timetable.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `stop` | string | yes | Bus stop name, street, postcode, station or area, a NaPTAN id such as 490004889E, or 'lat,lon'. |
| `route` | string | no | Optional bus route, for example 38 or N29. |
| `limit` | integer | no | Buses per stop. Default 4, maximum 8. |
| `stops` | integer | no | How many stops to show. Default 6, maximum 10. |

## Santander Cycles near a place (`bike_availability`)

**Read.** Changes nothing. Live data, so the same call can give a different answer later.

Use this when the user asks for a Santander Cycles (Boris bike) docking station, how many bikes or e-bikes are free, or where to dock. Search by docking station, street or area name. Live TfL data.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `near` | string | yes | Docking station, street or area name, for example Waterloo or Hoxton. |
| `limit` | integer | no | How many docks to list. Default 8, maximum 20. |

## London events and what's on (`search_events`)

**Read.** Changes nothing.

Use this when the user asks what's on in London, or for dates, times, prices or tickets for a live show by name, including West End musicals and plays such as Hamilton or The Lion King (put the name in keyword and set days to 14 or more). Also for gigs, concerts, theatre, comedy, club nights, festivals, exhibitions, family days out, Christmas or seasonal events, food and drink events, workshops, or things to do on a date or this weekend. For films at cinemas use film_showtimes instead. Returns events with date, time, venue, postcode, price and the ticket link, from Skiddle listings. near is a London area, station or 'lat,lon' (default central London); date is the first day (YYYY-MM-DD, default today) and days how many days to cover (for 'this weekend' give Saturday's date and days 2). Listings are ticketed events, so many free events are missing.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `near` | string | no | Optional London area, station, postcode district or 'lat,lon', for example Soho, Brixton, King's Cross or SE1. Default central London. |
| `date` | string | no | Optional first day, YYYY-MM-DD in London. Default today. |
| `days` | integer | no | How many days from date to cover. Default 1, maximum 31. |
| `startAfter` | string | no | Optional earliest start, HH:MM. For 'evening' use 17:00. |
| `startBefore` | string | no | Optional latest start, HH:MM. |
| `category` | string | no | Optional kind of event. One of: music, nightlife, theatre, comedy, arts, family, sport, festivals, seasonal, food, experiences, workshops. |
| `keyword` | string | no | Optional words to match, for example an artist, show, 'christmas market', 'jazz' or 'musical'. |
| `radiusMiles` | number | no | Optional search radius in miles. Default 2 around a place, 10 for all of London; maximum 20. |
| `limit` | integer | no | Events to list. Default 10, maximum 25. |

## Plan a London outing (`plan_outing`)

**Read.** Changes nothing.

Use this when the user wants a plan with more than one part: something to do plus getting there, getting home or halal food. For example 'a film in Brixton tonight from Old Street, halal food first, home by 11'. One call replaces separate searches for films, events, classes, food and journeys: it compares everything on that day, checks live travel both ways, and returns one timed plan with booking links, up to two alternatives and the weather forecast for the trips there and home. Pass every constraint the user gave. For a single fact (showtimes, one journey, line status) use the specific tool.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `activity` | string | no | film, event (gig, theatre, comedy), class (yoga, spin, swim) or any (films and events, the default). One of: film, event, class, any. |
| `what` | string | no | Optional film title, show, artist, kind of event or kind of class, in the user's own words: comedy, something festive, jazz, a horror film, spin, for kids. |
| `area` | string | no | Where the outing should be: a London neighbourhood, station or postcode district. Default near from. |
| `from` | string | no | Where the user starts: a station, area or postcode district. Do not ask for a home address. |
| `home` | string | no | Where they go afterwards. Default the same as from. |
| `date` | string | no | YYYY-MM-DD in London. Default today. |
| `freeFrom` | string | no | Earliest HH:MM they can set off, for example when work ends. |
| `startAfter` | string | no | Earliest HH:MM the film, event or class may start. For 'evening' use 17:00. |
| `startBefore` | string | no | Latest HH:MM it may start. |
| `homeBy` | string | no | Latest HH:MM they must be home. |
| `halalFood` | string | no | Add a halal meal before or after. Only halal places are covered; leave out for other food. One of: before, after. |

## Live National Rail departures (`rail_departures`)

**Read.** Changes nothing. Live data, so the same call can give a different answer later.

Use this when the user asks when the next train is from a National Rail station, which platform, whether a train is delayed or cancelled, or for trains from one station to another (for example Clapham Junction to Brighton, or London Bridge to Gatwick Airport). Give a station name or its three-letter code; to limits the board to trains that stop at that station and adds the fastest one. Returns live departures with platform, expected time, delay or cancellation reasons, arrival time at the destination and current disruption, for the next two hours. For the main London stations and routes it also gives what usually runs (usual): first and last trains, journey time and platforms, from our own record. The answer says when it was last updated (lastUpdated, ageSeconds, freshness: fresh or stale). Live National Rail data, not a timetable. For Tube stations use next_arrivals.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `station` | string | yes | Departure station name or CRS code, for example Clapham Junction, London Victoria or CLJ. |
| `to` | string | no | Optional destination station name or CRS code, for example Brighton or BTN. |
| `limit` | integer | no | How many departures. Default 8, maximum 15. |

## One train's stops and times (`rail_service`)

**Read.** Changes nothing. Live data, so the same call can give a different answer later.

Use this when the user asks where a particular train stops, when it gets to a station, or how late it is running along the way. Give the serviceId from rail_departures. Returns every calling point with scheduled, expected or actual times, the platform and any delay or cancellation reason. The answer says when it was last updated (lastUpdated, ageSeconds, freshness). Service ids expire once the train has run. Live National Rail data.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `serviceId` | string | yes | serviceId of a train from a rail_departures answer. |

## Count UK companies by town and industry (`company_counts`)

**Read.** Changes nothing.

Use this when the user asks how many companies there are, opened, closed or are insolvent, in a town, an industry or the whole UK, or which towns or industries have the most. For example: how many restaurants opened in Leeds this year, which towns have the most new software companies, how many construction companies in Bristol are in administration. One call answers it from the whole register. It gives totals only and never names a company. Closures are known only from when we began recording them, and the answer says when that was.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `what` | string | no | registered: on the register now (default). opened: set up in the period. closed: left the register in the period, with openings alongside. insolvent: in liquidation, administration or similar now, or since the period began if period is given. One of: registered, opened, closed, insolvent. |
| `town` | string | no | Postal town of the registered office, for example Leeds. Leave out for the whole UK. |
| `industry` | string | no | An everyday word (restaurants, construction, software, pubs) or UK SIC 2007 codes, whole or the first digits, separated by commas (56101,56102 or 43). |
| `period` | string | no | For opened (default this_year) and closed (default this_month). One of: last_7_days, last_30_days, this_month, this_year, last_12_months. |
| `rankBy` | string | no | Also list the top 10 towns or industries. One of: town, industry. |

## London weather forecast (`weather_forecast`)

**Read.** Changes nothing. Live data, so the same call can give a different answer later.

Use this when the user asks about the weather, or whether to expect rain, wind, heat or cold, in London up to about 9 days ahead. For example: will it rain in Hackney at 6pm, which day this weekend is drier for Hyde Park, do I need a coat in Croydon tomorrow. Give the area, station or postcode in near. The forecast is for the nearest of our points across London, at most 4 km away, and the answer says which. It covers London only. Gives temperature, feels-like, rain or snow in mm, wind and cloud: hourly for about two and a half days, then in 6-hour steps. It gives amounts of rain, not always a chance of rain, and does not include official severe weather warnings or past weather.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `near` | string | no | A London area, station or postcode, for example Hackney or SE1 9SG. With latitude and longitude, the name to show for that point. |
| `latitude` | number | no | Instead of near, a point in London in decimal degrees. Two decimals are enough. |
| `longitude` | number | no | With latitude, in decimal degrees, negative to the west. |
| `date` | string | no | First day wanted, YYYY-MM-DD, London time. Leave out to start now. |
| `days` | integer | no | How many days, 1 to 9 (default 1). One day is hourly where available; more days come in 6-hour steps. |

## Check a London rent (`rent_check`)

**Read.** Changes nothing.

Use this when the user asks what rent is normal in a part of London, whether a rent they were quoted is high or low, or how rents there are changing. For example: is £1,900 a lot for a one-bed in E8, what does a two-bed cost in Peckham, have rents in Camden gone up. Gives official rents actually recorded: the median, the range the middle half pay and how many rents that is based on, by postcode district or borough, plus the borough's latest monthly average and yearly change. With workplace, adds the commute from there. London only. It has no listings of homes to let.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `area` | string | yes | A London postcode, postcode district, borough or neighbourhood, for example E8, SE15 4QN, Camden or Peckham. London for the whole city. |
| `bedrooms` | string | no | room: a room in a shared home. studio, or the number of bedrooms. Leave out for every size. One of: room, studio, 1, 2, 3, 4+. |
| `rent` | number | no | The rent to check, in pounds a month. Turn a weekly rent into a monthly one first: times 52, divided by 12. |
| `workplace` | string | no | Where the commute goes to: a station, area or postcode, for example Bank, Canary Wharf or EC2A 4NE. |

## Find London areas by rent and commute (`rent_search`)

**Read.** Changes nothing. Live data, so the same call can give a different answer later.

Use this when the user asks where in London they could afford to rent, especially within reach of work. For example: where can I rent a one-bed for £1,600 within 40 minutes of Bank, which areas have rooms under £900 near Canary Wharf. Holds the budget against the official rents recorded in every London postcode district, and with workplace gives each one's commute from TfL and sorts by it. It names areas, not homes to let. Use rent_check for more on one area.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `budget` | number | yes | The most the user would pay, in pounds a month for the whole home, or for the room if bedrooms is room. For people sharing a home, add up what they each pay. |
| `bedrooms` | string | yes | room: a room in a shared home. studio, or the number of bedrooms. One of: room, studio, 1, 2, 3, 4+. |
| `workplace` | string | no | Where the commute goes to: a station, area or postcode, for example Bank, Canary Wharf or EC2A 4NE. |
| `maxMinutes` | integer | no | The longest commute, door to door, in minutes: 10 to 120 (default 45). Only used with workplace. |

## Prayer times in London and the UAE (`prayer_times`)

**Read.** Changes nothing.

Use this when the user asks for Muslim prayer times, the next prayer, or suhoor and iftar times in London or the United Arab Emirates. For example: when is Maghrib in London today, what time is Fajr in Dubai tomorrow, Ramadan timetable for Abu Dhabi, is there time to pray Asr before a 16:00 film. Gives Fajr, sunrise, Dhuhr, Asr, Maghrib and Isha, the next prayer, and when to stop eating for a fast; London also gets the later Hanafi Asr. With ramadan, gives the whole of the current or next Ramadan, with its expected start. The times are calculated, not copied from a mosque or authority, so they can differ by a few minutes: always pass on the note to follow the mosque's or official timetable, above all for fasting. It has no congregation (jamaah or iqamah) times and covers nowhere else.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `place` | string | yes | Use London for any area of London. UAE gives all its main towns side by side for one day. One of: London, UAE, Dubai, Abu Dhabi, Sharjah, Ajman, Umm Al Quwain, Ras Al Khaimah, Fujairah, Al Ain. |
| `date` | string | no | First day wanted, YYYY-MM-DD, at the place. Leave out for today. |
| `days` | integer | no | How many days, 1 to 31 (default 1). |
| `ramadan` | boolean | no | true for the whole of Ramadan: the one under way on date, or the next one. days is then ignored. |

## London data for 3D cities, games and simulations (`simulation_data`)

**Read.** Changes nothing. Live data, so the same call can give a different answer later.

Use this when the user is building a 3D city, game, map or simulation of London and wants real data in it: live moving trains, the rail network, bike docks, road closures or bus stops. Gives URLs the program fetches itself as JSON, with no key and from any web page, plus the fields, how often to refresh, and code to load the data and animate trains. Leave out feed for the full list and starter code; name one feed to see its fields and a real sample record. Covers London transport. It does not have building shapes, terrain, station depths or people.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `feed` | string | no | One feed to look at closely. Leave out for all of them. One of: network, trains, bikes, roads, bus-stops. |

## Show a board (`show_board`)

**Read.** Changes nothing.

Shows the user one board next to your answer. Call it at most once per answer, as the last call, after you have chosen what to recommend. Use it when the user has to choose between options, find a place or follow steps: times (showtimes, sessions, events or departures to pick from), map (where places or bus stops are), route (one journey's steps on a map), plan (a timeline of two or more things, such as travel, food and a film; always for a plan_outing answer), compare (two to four options side by side). Do not use it for a yes or no, a single fact, a phone number, line status, or when nothing suitable was found: answer those in words. In from, repeat the calls whose answers you used, with the same arguments, and use keep to show only what you recommend. Leave out calls that did not help. It looks nothing new up, so call the other tools first.

| Input | Type | Required | Meaning |
|---|---|---|---|
| `view` | string | yes | times, map, route, plan or compare. One of: times, map, route, plan, compare. |
| `title` | string | yes | A short heading for the user, up to 60 characters, for example 'Dune near Hackney tonight'. |
| `from` | array | yes | The calls to show, in the order they should appear. |
