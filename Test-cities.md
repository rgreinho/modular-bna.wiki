Given the fact that we replay the modular BNA on all the cities that currently exist in the City Ratings, we decided to look for some cities with relevant features to validate the new design/component of the modular BNA.

## Sizes

- 🔵 XS: runs under 5 min
- 🟢 S: runs under 15 min
- 🟡 M: runs under 60 min
- 🟠 L: runs under 180 min (1/8 day)
- 🔴 XL: runs under 360 min (1/4 day)
- 🟣 XXL: runs under 720 min (1/2 day)

## Sample cities

| Size | City          | State         | Country | Compare | Reason                                                                                                                      | Duration |
|:----:|---------------|---------------|---------|:-------:|-----------------------------------------------------------------------------------------------------------------------------|----------|
| 🔵   | Provincetown  | Massachusetts | USA     | ✅       | This is the US city with the highest score in the city ranking. It is also small enough to run the tests in a few minutes. | 00:04:35 |
| 🟡    | Flagstaff     | Arizona       | USA     | ❌       | It was part of our initial test suite. Small enough, but quite complete.                                                                                                                            | 00:34:17 |
| 🔴   | Valencia      | -             | Spain   | ❌      | A non-US city with a fantastic bike network.                                                                               | 04:16:07|
| 🟣    | Washington    | DC            | USA     | 🚧       | A very multi-modal city which is often recommended in PostGIS tutorials due to its completeness. Also it is not a "true" US state, therefore it is another edge case.                            |  08:00:00+  |
| 🔵   | Crested Butte | Colorado      | USA     | ✅       | The city has a space in its name.                                                                                           | 00:04:15 |
| 🔵   | Santa Rosa    | New Mexico    | USA     | ✅       | The city and the state have a space in their names.                                                                          | 00:02:51 |
