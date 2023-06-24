Given the fact that we replay the modular BNA on all the cities that currently exist in the City Ratings, we decided to look for some cities with relevant features to validate the new design/component of the modular BNA.

## Sample cities

| City          | State         | Country | Compare | Reason                                                                                                                      |
|---------------|---------------|---------|---------|-----------------------------------------------------------------------------------------------------------------------------|
| Provincetown  | Massachusetts | USA     | ✅       | This is the USA city with the highest score in the city ranking. It is also small enough to run the tests in a few minutes. |
| Flagstaff     | Arizona       | USA     | ❌       |                                                                                                                             |
| Valencia      | -             | Spain   |         | An non-US city with a very good bike network.                                                                               |
| Washington    | DC            | USA     |         | A very multi-modal city which is often recommended in PostGIS tutorials due to its completeness.                             |
| Crested Butte | Colorado      | USA     |         | The city has a space in its name                                                                                            |
| Santa Rosa   | New Mexico    | USA     |  ✅       | The city and the state have a space in their names                                                                          |
