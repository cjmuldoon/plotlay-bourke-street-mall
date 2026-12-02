# People in Bourke Street Mall at 1 pm, and what cars would do to it

Bourke Street Mall, Melbourne, between Elizabeth and Swanston Streets, played as a street scene in
[Plotlay](https://www.getplotlay.com): about 700 people at once walking from entrance to entrance round what stands in
the street, waiting at the lights and keeping out of the way of route 86 and 96 trams running at their timetabled times.
Then a second design option with a roadway back, and the same people.

**This is an illustration of a scenario from the flows entered, not a forecast or a calibrated pedestrian model.**

The showcase: [getplotlay.com/showcase/bourke-street-mall](https://www.getplotlay.com/showcase/bourke-street-mall/)

![People per m² in both options](visuals/density_maps.png)

## What the scene found

Measured 13:00 to 13:10 after a three minute warm-up, seed 7. People per m² in each area's busiest minute, with
Fruin's level of service for walkways:

| Area | The mall today | Cars back (illustration) |
|---|---|---|
| North footpath (5 m from the shops) | 0.13 (A) | 0.46 (C) |
| The mall, north half | 0.06 (A) | 0.44 (C) |
| South footpath (5 m from the shops) | 0.11 (A) | 0.13 (A) |
| The mall, south half | 0.04 (A) | 0.12 (A) |
| Elizabeth Street corner, mall side | 0.38 (B) | 1.02 (D) |

The median walk takes 136.7 s in the mall today and 162.2 s with cars back; the median time lost to waiting and
crowding is 26.8 s against 62.4 s.

The entrance flows were fitted to four City of Melbourne pedestrian sensors, the 1 pm hour on Tuesdays to Thursdays in
October and November 2026 (25 days):

| Sensor | Counted an hour | In the scene |
|---|---|---|
| Bourke Street Mall (North), Bou292 | 2,609 | 2,598 |
| Bourke Street Mall (South), Bou283 | 1,916 | 2,154 |
| 197 Elizabeth Street, Eli197 | 1,842 | 1,866 |
| Little Collins St-Swanston St (East), Swa148 | 1,740 | 1,722 |

## The files

| File | What it holds |
|---|---|
| `data/street_parts.geojson` | Every part of the street scene (walking areas, obstacles, roads, crossings, entrances, lanes, lights, stops, measured areas, counters) with its settings and the option it belongs to |
| `data/density_the_mall_today.geojson`, `data/density_cars_back.geojson` | People per m² in 2 m cells: the mean over the ten minutes and the busiest minute |
| `data/areas.csv` | Each measured area per option: mean and busiest minute per m², level of service |
| `data/counters.csv` | Each counter per option: people an hour each way, against the count |
| `data/crossings.csv` | Waiting at each crossing, in person-seconds, and the longest queue |
| `data/vehicles.csv` | Trams, buses and cars per lane: an hour, time stopped, mean speed |
| `data/trips.csv` | Walk times by entrance pair: median, 90th percentile, time alone and time lost |
| `data/entrances.csv` | Each entrance's flow in people an hour, as fitted |
| `data/runs.json` | The whole comparison: people in the street minute by minute, walk summaries, findings, settings and sources |
| `data/sensor_counts_1pm.csv`, `data/sensor_averages_1pm.csv` | The City of Melbourne counts used, day by day, and their averages |
| `data/tram_times_20261209.csv` | PTV tram times on Wednesday 9 December 2026 at the stops the scene uses |
| `python/bourke_street_mall.ipynb` | Reads `data/`, checks the scene against the sensors, redraws the figures in `visuals/` |

GeoJSON is in longitude and latitude (WGS 84).

The CSV files open in Power BI Desktop with Get data, Text/CSV, or in pandas.

## Run the notebook

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r python/requirements.txt
cd python && jupyter notebook bourke_street_mall.ipynb
```

## How it was made

In Plotlay, each shape on the plan was marked as a part of the street (Ctrl+K, Street scene), the cars back layout drawn
in a second design option, and both options compared over the same minutes. People follow a social force model
(Helbing and Molnar 1995; Helbing, Farkas and Vicsek 2000) toward their destination entrance; vehicles follow the
intelligent driver model (Treiber, Hennecke and Helbing 2000) and stop for red lights, at stops and for people in the
way. Open the example at [app.plotlay.io/?example=bourke-street-mall](https://app.plotlay.io/?example=bourke-street-mall).

## Read it carefully

- The scene shows what the flows entered do in the street as marked. Real people stop at shop windows, walk in groups
  and change their plans; here each walks from one entrance to another.
- The flows were fitted to four sensors. Other places in the street have no count to check against.
- Cars back is our assumption: a 20 m roadway, 5 m footpaths, the signal times and 300 cars an hour each way. People
  would also come and go differently if the street changed; here the flows stay the same on purpose.
- One ten minute window and one random seed.

## Licences and credits

Code under the MIT licence (`LICENSE`); `data/` under the Open Database Licence 1.0 (`LICENSE-DATA`), except the
sensor counts and tram times, which keep their CC BY 4.0 licences; figures under CC BY 4.0. Details and credits in
`NOTICE`. Street: © OpenStreetMap contributors. Pedestrian counts: City of Melbourne. Timetables: Public Transport
Victoria. Independent work using open data, not endorsed by the City of Melbourne or PTV.
