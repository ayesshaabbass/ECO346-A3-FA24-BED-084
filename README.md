# ECO346-A3-FA24-BED-084

**Registration number:** FA24-BED-084
**Focus country:** Honduras (HND). Rule: k = ((84 − 1) mod 217) + 1 = 84, and the 84th row of `countries.csv` is Honduras.
**Language:** Python (Google Colab)

## Question 1: From a raw World Bank file to a world map

### 1.1 Reading, reshaping and removing the aggregates

The raw file was read with its four note lines skipped, and reshaped from one column per year to one row per country-year (17,556 rows). It was joined to the metadata file on the country code: 17,490 of the 17,556 rows matched. The only unmatched code was INX (Not classified), which is not an economy. Aggregates have no Region and were removed.

- Economies remaining: 217
- Economies with a value for 2023: 174

### 1.2 Joining the 2023 values to the map

| Join key | Map units (of 177) that receive a value |
|---|---|
| ISO_A3 | 141 |
| ISO_A3_EH | 143 (best key) |
| ADM0_A3 | 142 |

Each join kept all 177 map units, so no unit was duplicated.

### 1.3 Anti-joins, recoding and explanation

Using ISO_A3_EH, the anti-joins gave 34 map units with no value and 31 countries with a 2023 value but no map unit. Kosovo appears in both: it is coded -99 on the map but XKX by the World Bank. After recoding Kosovo's key to XKX, 144 of the 177 map units have a value.

ISO_A3 holds -99 which is a placeholder meaning no code, for Norway and France so they cannot match the World Bank's NOR and FRA meanwhile ISO_A3_EH has the proper codes. Many map units still have no value: 26 are World Bank economies with no 2023 figure (such as Cuba and Afghanistan) and 7 are not World Bank economies (such as Taiwan and Antarctica). Conversely 31 countries with values, mostly small islands like Malta and Tonga, have no unit on the 177-unit map.

### 1.4 Focus country: Honduras

Honduras has a 2023 value of 26.10 (% of GDP), and it has a map unit after the join.

### 1.5 Map of 2023 remittances

![Question 1 map](figures/q1_map_equal_earth.svg)

Equal Earth projection (EPSG:8857), Antarctica left out, sequential palette (light to dark) with six classes (0-1, 1-2, 2-5, 5-10, 10-20, 20+ % of GDP). The classes are narrower at the low end because most countries have low values. Areas with no data are gray and labeled 'No data'.

---

## Question 2: Projections change what a map says

### 2.1 Continents' shares of total map area (Antarctica excluded), %

| Continent | Web Mercator (EPSG:3857) | Equal Earth (EPSG:8857) |
|---|---|---|
| Asia | 14.4 | 23.1 |
| Africa | 10.2 | 22.2 |
| North America | 34.6 | 18.1 |
| Europe | 31.1 | 17.1 |
| South America | 6.4 | 13.2 |
| Oceania | 3.3 | 6.3 |
| Seven seas (open ocean) | 0.0 | 0.0 |

Note: In this map's `CONTINENT` column Russia is classed as Europe, so Europe's share includes Russia.

### 2.2 The Question 1 map in two projections

![Question 2 maps](figures/q2_projections.svg)

Both panels use the same classes and the same colors. Left: Web Mercator. Right: Equal Earth.

### 2.3 Which projection should a choropleth use?

A choropleth should use Equal Earth. Colored regions are judged by how much of the map they cover so area must be true. Web Mercator keeps shapes but distorts area: it gives Europe (including Russia) 31.1% of the area against 17.1% in Equal Earth and Africa only 10.2% against 22.2%. Greenland also looks far larger than it is. Mercator suits street-level maps, where local shapes matter but for a world map it inflates northern regions and shrinks tropical ones. Equal Earth gives up exact shapes but its areas are comparable.

---

## Question 3: Mapping change

### 3.1 Change in remittances, 2013 to 2023 (percentage points of GDP)

- Economies with a value in both years: 167
- Countries on the map with a change: 141
- Of which show a fall: 57
- Largest rise: Nicaragua, from 9.85 to 26.18, a change of +16.34 percentage points
- Largest fall: Armenia, from 19.71 to 6.40, a change of −13.32 percentage points
- Honduras (focus country): from 16.75 to 26.10, a change of +9.36 percentage points

### 3.2 Map of the change

![Question 3 map](figures/q3_change_map.svg)

Equal Earth projection (EPSG:8857), Antarctica left out. Diverging palette (red = fall, blue = rise) with the midpoint at zero and the same length on both sides (−20 to +20). Gray means no data: No change can be computed because a value is missing in 2013 or 2023.

### 3.3 Why the midpoint must be zero

The midpoint must be zero because the sign carries the message: red marks a fall, blue a rise, and the neutral color means no change. With another midpoint, a country with no change would look as if it had risen or fallen. The two sides must have equal length. If the scale ran from −20 to +5, a fall of 5 and a rise of 5 would get different color strengths, so one direction would look stronger than the other.

---

## Bonus
**Dorling cartogram**

My Question 1 map draws countries by land area so Russia, Canada and Brazil dominate while populous countries with little land are hard to see. The cartogram sizes circles by population: India and China are the biggest. It shows that large circles such as China (0.12% of GDP) and the USA (0.03%) are pale while Pakistan (7.88%) and Bangladesh (5.05%) are dark which shows many people live in high-remittance countries, which the land-area map hides.
