# Changelog

## 0.15.1 - 2026-12-09

- Compact the general climate-chart legends to P10/P90, P50 reference period,
  IST and optional ICON. The matching aggregation and site-local time context
  now appear once in the chart header instead of on every series.
- Keep circular charts explicit as reference curves while retaining their
  reference periods and the selected day/rolling-window meaning in the header.

## 0.15.0 - 2026-12-08

- Align the precipitation day timeline to the declared preceding forecast
  intervals and local Recorder start intervals, including the local-day final
  hour and DST 23/25-hour days.
- Label the site timezone, separate “IST bis”, “Jetzt” and “Tagesende”, keep
  elapsed forecasts visible but muted, and render local rain as a stepped IST
  series.
- Move the <=0 °C forecast-temperature notice into a separate model-temperature
  band rather than the precipitation axis.
- Compare the Recorder IST value with P10, P50 and P90 of the same aggregation:
  local-calendar daily mean for 7/30 days and non-overlapping samples of the
  rolling seven-local-day mean for 90/365 days.
- Calculate the IST windows from complete hourly Recorder statistics. Missing
  or duplicate hours suppress only that point instead of silently changing the
  represented period; DST 23/25-hour local days remain valid.

## 0.14.2

- Avoid rebuilding the dry-window card for unrelated Home Assistant state
  updates, so vertical dashboard scrolling is no longer pulled back to the
  card while its horizontal planner position remains stable.
- Remove the delayed scroll restoration write; genuine planner updates restore
  only the inner horizontal overflow positions without touching page scroll or
  focus.

## 0.14.1

- Preserve the horizontal positions of the seven-day and EC46 week planners
  across ordinary Home Assistant state updates instead of snapping back to
  the first item on every Shadow-DOM render.

## 0.14.0

- Add `custom:nhz-climate-dry-window-card` for the dedicated bounded
  dry-window planning entity.
- Keep IFS-EPS rolling planning windows and EC46-EPS long-range tendency
  visibly separate; compare them only for identical validity intervals.
- Explain dry probability, precipitation P10/P50/P90, model provenance,
  coverage, stale snapshots and unavailable planning data explicitly.
- Read the lossless columnar v2 integration contract, keep the rendered DOM
  bounded, and derive lead days without mislabelling snapshot time as a model run.

## 0.13.1

- Add a dimensionally separate 0–72-hour ICON/IFS precipitation comparison
  with IFS P10/P50/P90 and event probability in point details.
- Add compact absolute 24/48-hour planning summaries without blending them
  into the hourly precipitation chart.

## 0.12.0

- Add an hourly precipitation day view with forecast amounts as bars, actuals
  as a line, a now marker and six-hour probabilities for at least 0.5 mm.
- Keep the newest forecast overlay for elapsed hours to make model quality
  directly visible without persisting frozen chart runs.
- Improve the exploratory data viewer with session/local token storage,
  multiple selectable series, labelled axes, accessible point values and
  automatic mode adjustments.

## 0.11.0

- Render duration-aware ventilation actions such as `Stoßlüften · 30 min`
  and `Nachtlüften möglich`.
- Prefer the selected 15-minute projection and the 8-hour projection while
  retaining the previous 1-hour/8-hour contract as a fallback.
- Keep normalized target-distance details in the room heading mouseover.

## 0.10.0

- Add compact per-room indoor-climate status and target deltas to the
  ventilation card.
- Show available 1-hour and 8-hour temperature/humidity projections.
- Keep optional theoretical air-only values in the `Luftgrenze` mouseover.
- Remove the redundant bottom work-value notice.
