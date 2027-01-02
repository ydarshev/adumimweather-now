# adumimweather-now, branch `events`

The chance of a windy day, sharav (a hot dry day), a day of 37 degrees and a night
of 6 degrees in Ma'ale Adumim for the next three days, and of a windy day for the
next nine, for https://adumimweather.co.il. Written once an evening; this branch
holds the last one (one commit). The branch `main` holds the station's readings (now.json).

`events.json`: `made` (UTC), `evening` (the date it was made on), `cycle` (the
model run it reads, UTC) and `days`: for each date (Israel time) and kind the
chance `p` (0-1), `level` (0 nothing to say, 1 possible, 2 likely) and `lead` (days
ahead). WIND50: a gust of 50 km/h or more. SHARAV: 4 degrees or more above the
season's normal, 27 at least, and humidity down to 20%. HEAT37: a high of 37 or
more. COLD6: a low of 6 or less. STORM65: a gust of 65 km/h or more. The wind of the day
that is on is corrected before each forecast by what the station has measured (`today`);
WINDPAST: a gust of 50 was measured that day, and no other is likely.
