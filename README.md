# ECO346 Lab Exam: FA24-BED-056

- Focus country: Algeria (DZA), k = 56
- Focus district: Muzaffar Garh (224), k = 56
- Changes: W2 (Robinson projection), D2 (seven Fisher-Jenks classes)
- Code: `code/ECO346_A3_FA24_BED_056.ipynb` (W2), `code/ECO346_A4_FA24_BED_056.ipynb` (D2)

## W2: Robinson projection

| Share of area (Antarctica excluded) | Equal Earth | Robinson |
|---|---|---|
| Africa | 22.2% | 19.2% |
| Europe | 17.1% | 20.7% |

Algeria area ratio (Robinson / Equal Earth): **0.90**

![W2](figures/w2_equal_earth_vs_robinson.svg)

**Prediction:** Algeria will look smaller and Africa's share will fall. Robinson is not equal-area. It enlarges high-latitude land, such as Europe and North America, much more than land near the Equator, so Africa's share of the total falls.

**Result:** In Robinson, Algeria's area is 0.90 of its Equal Earth area. Africa's share falls from 22.2% to 19.2%, and Europe's rises from 17.1% to 20.7%. The reason is the projection: Robinson is a compromise, not equal-area, so it enlarges high-latitude land compared with land near the Equator. For a choropleth, Equal Earth is the better choice.

## D2: Seven classes

Seven-class breaks (%): **1.46, 4.16, 9.57, 15.84, 23.79, 30.02, 37.68**

Muzaffar Garh: share 2.7%, **class 2 of 7** (class 1 of 5)

![D2](figures/d2_five_vs_seven_classes.svg)

**Prediction:** Muzaffar Garh will be in class 2. With seven classes, the first break falls from 2.75% to 1.46%. Muzaffar Garh's share, 2.75%, now exceeds it and lies within class 2, which runs up to 4.16%.

**Result:** Muzaffar Garh moves from class 1 to class 2, although its share stays at 2.7%. With seven classes, the first break drops from 2.75% to 1.46%. This is the effect of classification: the number of classes and the break positions change how a district appears on a map.
