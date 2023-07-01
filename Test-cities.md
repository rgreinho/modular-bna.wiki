Given the fact that we replay the modular BNA on all the cities that currently exist in the City Ratings, we decided to look for some cities with relevant features to validate the new design/component of the modular BNA.

## Sizes

- 🔵 XS: runs under 5 min
- 🟢 S: runs under 15 min
- 🟡 M: runs under 60 min
- 🟠 L: runs under 180 min (1/8 day)
- 🔴 XL: runs under 360 min (1/4 day)
- 🟣 XXL: runs under 720 min (1/2 day)

## Sample cities

| Size | City | State | Country | Compare | Reason | Duration |
|:-:|---|---|:-:|:-:|---|---|
| 🔵 | Provincetown | Massachusetts | 🇺🇸 | ✅ | This is the US city with the highest score in the city rating. It is also small enough to run the tests in a few minutes. | 00:04:35 |
| 🟡 | Flagstaff | Arizona | 🇺🇸 | ❌ | It was part of our initial test suite. Small enough, but quite complete. | 00:34:17 |
| 🔴 | Valencia | - | 🇪🇸 | ❌ | A non-US city with a fantastic bike network. | 04:16:07 |
| 🟣 | Washington | DC | 🇺🇸 | 🚧 | A very multi-modal city which is often recommended in PostGIS tutorials due to its completeness. Also it is not a "true" US state, therefore it is another edge case. | 08:00:00+ |
| 🔵 | Crested Butte | Colorado | 🇺🇸 | ✅ | The city has a space in its name. | 00:04:15 |
| 🔵 | Santa Rosa | New Mexico | 🇺🇸 | ✅ | The city and the state have a space in their names. | 00:02:51 |
|  | L'Ancienne-Lorette | Québec | 🇨🇦 | 🚧 | Apostrophe and punctuation in name. |  |
|  | St. Louis Park | Minesota | 🇺🇸 | 🚧 | Punctuation in name. |  |
|  | Chambéry | - | 🇫🇷 | 🚧 | Accented letter. |  |
|  | Arcata | California | 🇺🇸 | 🚧 | Has two disconnected polygons for city boundary. |  |
| 🔵 | Rehoboth Beach | Deleware | 🇺🇸 | ❌ | Contains ocean within city boundary so would interact with `water blocks` census file. | 0:02:56 |
|  | Orange | New South Wales | 🇦🇺 | 🚧 | Australia has unusual ways of defining city boundaries, so alignment w/ OpenStreetMap named areas could be a challenge. |  |
|  | Cañon City | Colorado | 🇺🇸 | 🚧 | Letter w/ tilde. |  |


