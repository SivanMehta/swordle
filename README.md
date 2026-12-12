## Where does the data come from?

The dataset is derived from the medalists in every single events since the 2000 Sydney Olympics. We have to draw the line in the sand somewhere.

## What the colors mean mean

- Age - decade in which they were born
  - Green -> exact same decade
  - Yellow -> + or - a decade (70s + 80s)
  - Grey -> more than a decade apart (70s + 90s)
- Attendance at games
  - Green --> same as target
  - Yellow --> overlapping, but not the same
  - Grey -> no shared games
- Specialty
  - Separate by stroke (Free / Back / Breast, Fly, IM, Relays)
  - Green -> Won a medals in the same strokes (aaron piersol + ryan murphy)
  - Yellow -> Some overlap (lochte + phelps)
  - Grey -> No overlap (lily king + hubert kos)
- Gender
  - Green -> Same
  - Grey --> Different
  - No yellow
- Nation
  - Green -> Same country
  - Yellow -> Same continent (US + Canada)
  - Grey --> neither of the above (US + China)

## Data Schema

> These two files contain the same data. the JSON is derived from the CSV

### `data/events.csv`

- name
- gender
- event - (Free / Back / Breast, Fly, IM, Relays + distance)
- place - (gold / silver / bronze)
- games - Rio 2016, Tokyo 2020, Paris 2024 etc

For each event, there will be one entry per mdeal. That means for individuale events (100 backstroke), there will be 6 entries (M / F, Gold / Silver / Bronze). For relays there will be 24 (M / F, Gold / Silver / Bronze, 1 entry per person).

### `data/swimmers.csv`

```jsonc
{
  "name": "Joe Schmoe",
  "gender": "M",
  "nation": "Wakanda",
  "DOB": "1/1/2000"
}
```
