# GivEnergy battery cell delta

`packages/givenergy.yaml` works out a cell voltage delta for each of the five
GivEnergy battery packs, and alerts when any pack stays unbalanced.

## Sensors

| Entity | What it is |
| --- | --- |
| `sensor.givenergy_<serial>_cell_delta` | Highest cell voltage minus lowest, across the pack's 16 cells, in mV |
| `binary_sensor.givenergy_<serial>_cell_imbalance` | `on` once that pack has been over 50 mV for 15 minutes without a break |
| `sensor.givenergy_<serial>_cell_delta_7_day_average` | Time-weighted 7-day average of that pack's delta, in mV |
| `binary_sensor.givenergy_<serial>_cell_drift` | `on` once that 7-day average goes over 100 mV, `off` again below 90 mV |
| `binary_sensor.givenergy_dz2239r348_cell_imbalance_severe` | `on` once DZ2239R348 has been over 400 mV for 15 minutes without a break |
| `binary_sensor.givenergy_cell_imbalance` | `on` while any drift sensor, the DZ2239R348 severe sensor, or any other pack's imbalance sensor is `on`; this is what the alert watches |
| `alert.givenergy_cell_imbalance` | Phone notification while the binary sensor is `on`, repeated every 4 hours, can be acknowledged |

The serials are `dx2320g655`, `dz2324g237`, `dx2319r335`, `dz2239r348` and
`df2240g031`. Each delta sensor reads the `sensor.givtcp_<serial>_battery_cell_<n>_voltage`
entities that GivTCP publishes. It goes `unavailable` unless all 16 cells
report a value, so a missing cell can't make the spread look smaller than it is.

Each pack has its own 15-minute timer. Two packs that are each over the
threshold for 10 minutes, one after the other, won't raise the alert.

If a pack's delta sensor goes unavailable, its imbalance sensor keeps its last
state. A dropout therefore can't raise the alert, and it can't clear one
either, so the "cleared" message only arrives after a real reading. The drift
sensor holds its last state the same way.

There is one alert for all packs. While it is on and acknowledged, a second
pack going over doesn't notify again, so check `over_threshold` before
acknowledging a long-running drift alert.

The aggregate sensor has an `over_threshold` attribute that lists each
offending pack and its delta (the 7-day average, for a drift sensor). The alert
message uses it, along with the inverter SoC.

### Drift: the slow trend

Every pack has a 7-day average and a drift sensor, so a pack that is slowly
getting worse alerts even if its spikes never last 15 minutes. The healthy
packs average 5–10 mV; DZ2239R348, the worst, sat at 50–70 mV in November
2026, so 100 mV means it has roughly doubled.

### DZ2239R348

Since autumn 2026 DZ2239R348 has had an ageing cell. Its spread passes
150–250 mV on most overnight charges, so its 50 mV imbalance sensor would
alert nearly every night. That sensor still records but is left out of the
alert. A 7-day average is slow to show a sudden failure, so a severe sensor
alerts if the pack holds over 400 mV for 15 minutes; its overnight peaks
reached about 320 mV in autumn 2026. GivEnergy Ltd is in administration, so
there's no warranty route; a second-hand pack is the fallback if it keeps
climbing.

### Charge stop snapshot

`sensor.battery_soc_at_charge_stop` updates when a Predbat grid charge stops:
battery power rises above -300 W straight after a reading below -500 W while
Predbat is charging. Solar charging doesn't count. A charge that tapers off
gradually, or one that ends while GivTCP or HA is down, isn't recorded.

Its state is the inverter SoC at that moment. Its `packs` attribute holds each
pack's SoC, cell delta, highest cell and that cell's voltage. The cell
voltages update only every few minutes, so these are normally the last
readings taken under charge. `sensor.givenergy_dz2239r348_cell_delta_at_charge_stop`
records DZ2239R348's delta at the same moment.

A stop well below 100% with a wide delta on one pack is that pack's BMS ending
the charge: one cell has reached full first. On 2026-11-28 the charge stopped
at 77%, and DZ2239R348's own SoC jumped from 75% to 100% about a minute later.
If the SoC at stop keeps getting lower, or the same cell is highest each time,
that cell is losing capacity.

Both sensors keep long-term statistics, which store hourly mean, min and max.
Use min or max to read individual stops. Past values of `packs` are kept for
the recorder's 7 days.

## Reading the delta

These are LFP cells. Between roughly 15% and 95% SoC the voltage curve is so
flat that even a mismatched pack reads only a few mV, so a small mid-range
delta tells you very little. The curve only gets steep at either end:

- **Near full**, the delta shows how well the BMS is top-balancing. If it's
  high here but falls back after a few full charges, the cells are drifting
  and the balancing is catching them.
- **Near empty** (the reserve is 4%, so the packs do get there), the lowest
  cell falls away first. A high delta here points to one cell having less
  capacity than the rest. Balancing can't fix that.

Heavy charge or discharge current also opens up the spread for a while,
because each cell has slightly different internal resistance. The 15-minute
`delay_on` is there so those spikes don't reach the alert.

To change the 50 mV threshold, edit the `> 50` in each per-pack imbalance
sensor. The drift thresholds are the `90` and `100` in each drift sensor.

## Dashboard cards

Dashboards on this instance are storage-mode, so there's no dashboard YAML
in the repo. To add either card, paste it into a dashboard's card editor.

The recorder keeps only 7 days of state history, so a `history-graph` covers
the recent past at full resolution:

```yaml
type: history-graph
title: Battery cell delta
hours_to_show: 48
entities:
  - entity: sensor.givenergy_dx2320g655_cell_delta
    name: DX2320G655
  - entity: sensor.givenergy_dz2324g237_cell_delta
    name: DZ2324G237
  - entity: sensor.givenergy_dx2319r335_cell_delta
    name: DX2319R335
  - entity: sensor.givenergy_dz2239r348_cell_delta
    name: DZ2239R348
  - entity: sensor.givenergy_df2240g031_cell_delta
    name: DF2240G031
  - entity: sensor.givtcp_fd2308f368_soc
    name: SoC
```

SoC is on the same card so you can see which end of the curve a peak came
from. It gets its own `%` axis.

The delta sensors have `state_class: measurement`, so they also get long-term
statistics, which the recorder keeps indefinitely. For a trend over months,
plot the daily maximum:

```yaml
type: statistics-graph
title: Battery cell delta, daily peak
chart_type: line
period: day
days_to_show: 90
stat_types:
  - max
entities:
  - entity: sensor.givenergy_dx2320g655_cell_delta
    name: DX2320G655
  - entity: sensor.givenergy_dz2324g237_cell_delta
    name: DZ2324G237
  - entity: sensor.givenergy_dx2319r335_cell_delta
    name: DX2319R335
  - entity: sensor.givenergy_dz2239r348_cell_delta
    name: DZ2239R348
  - entity: sensor.givenergy_df2240g031_cell_delta
    name: DF2240G031
```

If one pack's daily peak keeps climbing while the others stay flat, that pack
has a weakening cell.

## What other owners see

This section is a paraphrase of a September 2026 discussion in the GivEnergy
Owners Facebook group, linked below. It's anecdote from owners, not guidance
from GivEnergy.

- **Single-digit deltas are normal.** One owner looking at their packs at low
  SoC asked whether 8–9 mV on two packs, against 2 mV on the other two, was a
  concern. The replies all said no, and other owners reported 1–2 mV.
- **The BMS balancer reportedly works to about 30 mV.** Don't expect it to hold
  the cells closer than that, so a delta under 30 mV is as good as it gets.
- **100–150 mV is where to start looking more closely.** A community session
  on battery management gave that as the figure that deserves attention. That
  puts the 50 mV threshold here well on the cautious side. It is an early
  warning, not a fault. If it goes off during ordinary deep discharges, raise
  it towards 100 mV.
- **Wayward cells at the ends are common.** One owner had a single cell
  drifting about 150 mV away from the rest, but only near full or empty, and
  back in line through the middle of the range. That's the LFP knee
  behaviour described above. They also found their packs drifted apart unless
  they did a full charge and discharge about once a fortnight.

## Further reading

- [Facebook group discussion of GivEnergy cell deltas](https://www.facebook.com/groups/1517262158723613/posts/2602772823505869)
  (you need to be logged in to Facebook to read it)
