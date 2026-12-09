# NHZ Climate Range Card

Home Assistant dashboard card distributed through a public GitHub repository. Install it as a HACS custom Dashboard repository; it is not listed in the HACS default catalog. The card contains no hostnames, tokens, or site credentials.

Current feature version: **0.15.1**.

![Rolling precipitation comparison with monthly P10–P90 ranges, historical means, and local actuals](docs/precipitation-year.png)

Maintainers must publish every deployable version with the **Publish HACS
release** GitHub Actions workflow. HACS deployments must use that published
release; commits from the default branch, direct file copies and changed
content behind an existing release URL are not supported deployment methods.

## Dependencies and installation

- The NHZ Climate HA integration and its climate-profile entities.
- `apexcharts-card` for the general-variable charts.
- Add `nhzgh/nhz-climate-range-card` in HACS → Custom repositories → Dashboard, then install it.
- Register `/hacsfiles/nhz-climate-range-card/nhz-climate-range-card.js` as a JavaScript module if HACS does not do so automatically.

Use `type: custom:nhz-climate-range-card`. Each graph needs a title, explanation, profile entity, and compatible source entity. The declarative `display_mode` selects the visualization semantics: `general`, `cumulative`, or `cumulative_year`. The card never reads the API token directly.

```yaml
type: custom:nhz-climate-range-card
default_range: 30d
graphs:
  - title: Regen
    explanation: flüssiger Niederschlag
    variable: rain
    profile_entity: sensor.example_rain_climate_profile
    source_entity: sensor.example_rain_rate
    monthly_comparison_entity: sensor.nhz_climate_example_rain_monthly_comparison
    display_mode: cumulative_year
```

`cumulative_year` uses a cumulative IST-versus-mean curve for 7, 30, and 90 days. The rolling 365-day view is a sequence of local-month rows: the P10–P90 band, white mean marker, and IST point share a full-width bar; its mouseover carries P10/P90, coverage and source. The compact month label contains IST, historical mean and delta. A year always means 365 rolling local days, so edge months are partial.

`cumulative` uses the same cumulative curve for all non-today ranges, while `general` uses the normal variable chart. Snow can use either cumulative mode without a special variable name. For every cumulative mode, **Heute** deliberately displays a note: seven days are the smallest meaningful comparison window. The `rain` actual can combine a configured local gauge, ERA5, and archived ICON hour by hour. For all-phase `precipitation`, the integration replaces only the modelled liquid component with that gauge and retains the modelled solid-water equivalent. Incomplete coverage is marked, not silently interpreted as zero.

`precipitation_view` remains a compatibility alias for existing dashboards, but new configurations should use `display_mode`.

For `general` charts the reference and IST always use the same statistical
object. The 7- and 30-day views show P10/P50/P90 of the historical distribution
of local-calendar **daily means** against the corresponding complete Recorder
daily mean. The 90- and 365-day views use rolling seven-local-day means and
sample every seventh endpoint to avoid visually presenting overlapping windows
as independent weekly values. A local window is omitted when an hourly Recorder
bucket is absent or ambiguous; the card does not replace gaps with zero. The
API-provided `local_start`/`local_end` boundaries make 23- and 25-hour DST days
explicit. Additive and circular variables use their matching sum or circular-
mean contracts instead.

## Dry-window card

`custom:nhz-climate-dry-window-card` presents the dedicated NHZ Climate
dry-window planning entity. Its probability is an ensemble probability for
the stated absolute window: a higher percentage means **drier**. P50 and
P10–P90 remain precipitation amounts in millimetres; they are never converted
to a probability.

```yaml
type: custom:nhz-climate-dry-window-card
entity: sensor.example_dry_window_planning
title: Ernte- und Trockenfenster
default_window: 24
```

`entity` is required; `title` and `default_window` (24 or 48) are optional.
Clicking the heading opens the normal Home Assistant more-info dialog. The
card uses every supplied rolling window, but bounds the view: the next seven
available local start dates show the driest real start window per model/day, explicitly
labelled as a selection from the rolling starts. The hero names the best real
IFS window among those next seven start dates; it does not rank IFS against
the longer EC46 horizon. Incomplete coverage or stale upstream snapshots
are marked instead of being treated as dry weather.

IFS-EPS and EC46-EPS stay in separate sections. EC46 days 16–46 are a compact
weekly orientation: each block states the median and range of its rolling
window probabilities, not a fabricated weekly probability. The optional
day-10–15 comparison appears only where IFS and EC46 share exactly the same
validity interval; it reports separate model medians and their deviation. The
card neither time-shifts nor silently blends them. A provider run timestamp is
used as lead-zero only when the source certifies one; the present snapshot is
labelled as retrieval time, while nominal day-3/day-10 starts supply the
documented fallback origin.
Unavailable entities, missing window durations, and partial coverage have
explicit human-readable states.

For the day view, each forecast precipitation value is rendered as its actual
preceding interval `[valid_at − 1 h, valid_at)`, while the local Recorder rain
observation remains keyed to its interval start. This keeps the IST/forecast
hand-over aligned, includes the final hour ending at local midnight, and also
works on 23- and 25-hour DST days. Labels and mouseovers use the site timezone.
Elapsed forecast hours stay visible but muted so model quality can be checked;
local rain is a stepped IST line with its own “IST bis” marker. “Jetzt” and
“Tagesende” are separate markers. A blue band marks forecast intervals whose
**model temperature** is at or below 0 °C; it is deliberately outside the
millimetre scale. Six-hour probability labels mean the probability of at least
0.5 mm precipitation in the corresponding block.

When the profile entity exposes the additive `forecast_comparisons` attribute,
an IFS 0–72-hour precipitation comparison is rendered in a separate compact
six-hour interval-sum panel. It is never merged into the hourly ICON/IST
chart, and it is not rendered as a temperature series. An optional
`forecast_planning` attribute adds compact absolute P10–P90/P50 and
dry-probability values for 24 and 48 hours. No climatological anomaly or
category is inferred by the card.

## Ventilation card

`custom:nhz-climate-ventilation-card` discovers the local NHZ Climate
ventilation decision entities through their `advisory_only` attribute. It
shows one clickable row per room plus a summary; clicking a row opens Home
Assistant's normal more-info dialog. The main value is always the last
confirmed recommendation. During the 15-minute stability interval, the
candidate, remaining time and its separate humidity/thermal assessment appear
as a secondary “Wird geprüft” block. When the advisory entity exposes the
optional indoor-climate projection attributes, each room also shows its compact
climate status, target deltas, and the estimated 1-hour and 8-hour result. A
theoretical air-only result is available as a mouseover labelled “Luftgrenze”.
Technical psychrometric values are intentionally kept out of the visible card.
Active rain or gust safety locks are labelled explicitly.

When the advisory entity publishes `recommended_action`, the room heading uses
the duration-aware label `Stoßlüften · N min`, `Lüften empfohlen`,
`Nachtlüften möglich`, `Nicht lüften`, or `Nicht erforderlich`. A configured
`recommended_duration_minutes` selects the corresponding 15-minute projection
(`15m`, `30m`, `45m`, `60m`) plus the `8h` projection; older `1h`/`8h`
attributes remain supported. Optional normalized target-distance values are
available as a heading mouseover and are not shown as technical card content.

```yaml
type: custom:nhz-climate-ventilation-card
title: Lüftung
```

To limit the card to selected rooms, pass their decision entity IDs explicitly:

```yaml
type: custom:nhz-climate-ventilation-card
title: Lüftung Erdgeschoss
entities:
  - sensor.example_living_room_window_decision
  - sensor.example_kitchen_window_decision
```
