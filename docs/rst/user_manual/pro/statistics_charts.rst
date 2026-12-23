.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _pro_chart_view:
.. _pro_chartbox_layout:

#################
Statistics Charts
#################

A *Statistics Chartbox* plots pre-computed DDS metrics (such as latency, throughput, and packet
counts) collected from the monitored DDS network.
Where :ref:`Topic Charts <topic_charts>` work with raw values published on user-defined topics,
Statistics Charts show the statistical summaries computed by the *Fast DDS* statistics module.

Two chart modes are available:

* **Historical** - displays data over a user-specified past time range, using a fixed time window
  and an aggregation operation (mean, median, standard deviation, etc.).
* **Real-time** - updates continuously as new statistical samples arrive, scrolling the time axis
  forward as the session progresses.

Multiple series from different entities can be overlaid on the same chart.

Opening a Statistics Chart
==========================

To create a new Statistics Chartbox:

* Use **Add → Statistics Chart** in the application menu.
* Click the |historical_chart| button for a historical chart or |dynamic_chart| for a real-time
  chart in the shortcuts bar.
* Click the **Statistics Chart** card of a new tab.
* Click the three-dots button in any pane header, choose **Split right** or **Split down**, and
  select **Statistics Chart** from the pane-type menu, or choose **Replace panel** to replace the
  current pane with a Statistics Chart.

.. thumbnail:: /rst/figures/screenshots/statistics_charts_pro.png
    :align: center

.. _pro_create_new_series_layout:

Series Management
=================

**Adding a series:**

A real-time chart opens empty. A historical chart opens with the series chosen in its settings (see
:ref:`below <pro_statistics_chart_creation>`).
To add series, click **Add Series** in the **SERIES** section of the
:ref:`statistics_chart_config` sidebar to expand the inline series creation form.
Each series tracks one data kind for one or more entities over the configured time window.

**Editing a series:**

Right-clicking a series name in the legend opens a context menu with the following options:

* **Rename series** - assign a custom display name.
* **Change color** - open a color picker to assign a custom line color.
* **Hide series** / **Display series** - toggle visibility without removing the series.
* **Set max data points** (real-time charts only) - limit how many data points this series retains
  in memory.
* **Remove series** - permanently delete the series from the chart.
* **Export to CSV** - export only this series to a CSV file.

**Bulk actions:**

The **ACTIONS** section of the :ref:`statistics_chart_config` sidebar provides:

* **Show All Series** - reveal every hidden series.
* **Hide All Series** - hide every series at once.
* **Save Screenshot** / **Copy Screenshot** - save the chart as an image or copy it to the clipboard.
* **Export to CSV** - export every series in this chart to a CSV file.

Chart Header Controls
=====================

The Chartbox toolbar has these actions, from left to right:

* |resize| **Reset View** - returns both axes to their default range, fitting all visible data.

* |legend_fill| **Show Legend** / |legend| **Hide Legend** shows or hides the legend listing all active series and their colors.

* |alert| **Add alert** (real-time charts only) - creates an :ref:`alert <pro_alerts_panel>` on the statistic of one
  of the series.

* |play| / |pause| **Lock / Resume chart scroll** (real-time charts only) - freezes or resumes the
  time-axis scroll.
  While paused, data keeps arriving but the view stays fixed, so you can zoom and pan over
  historical data.

* |question| **Help** - opens a contextual help panel with usage tips and a link to this
  documentation page.

* |expand_square| / |collapse_square| - maximizes or minimizes the pane; click again to restore the previous
  layout.

* |gear| **Panel Settings** - opens the :ref:`statistics_chart_config` sidebar for this chart.

* |three_dots_menu| **Panel Actions** moves the pane to another tab, replaces it or opens another view next to it.

* |cross| **Close** - removes the chart from the workspace.

Interactive Chart Controls
==========================

The chart area supports these mouse and keyboard interactions:

* **Click a data point** to display an info box showing its exact timestamp and value.
* **Scroll wheel** to zoom the X axis in and out.
* **Ctrl + scroll wheel** to zoom the Y axis in and out.
* **Shift + drag** to zoom into a selected area.
* **Ctrl + click and drag** to scroll (pan) the axes without zooming.
* **Escape** hides the data point info box.

.. _statistics_charts_config:

Right-Side Configuration Panel |Pro|
====================================

.. _pro_statistics_chart_creation:
.. _statistics_charts_data_kinds:

A new Statistics Chart opens with its sidebar, headed **NEW STATISTICS CHART**. Choose the settings and click
**Open chart**:

* **Chart type** - *Live (real-time)* or *Historical*.
* **Data kind** - the statistic to plot.
* For a historical chart, also the **Source**, the **Target** when the statistic needs one, the **Statistic**, and
  the time range.

The time window, the update period and the maximum number of points of a real-time chart are set once it is open.

Once the chart exists, the :ref:`statistics_chart_config` sidebar (opened via the |gear| button),
headed **STATISTICS CHART LIVE** or **STATISTICS CHART HISTORICAL**, shows the following sections:

* **PANE SETTINGS** - change the chart type, data kind, and related settings, then click
  **Apply settings** to rebuild the chart with them. This removes its series.
* **CHART NAME** - rename the chart title shown in the pane header.
* **DISPLAY** - toggles for legend, data points, and running (pause/resume ingestion); for real-time
  charts also the update period and max points.
* **SERIES** - list of active series with per-series controls; **Add Series** button to expand
  the inline form for selecting the source, target, and statistic.
* **AXES** - time window, lock Y axis or X axis to a fixed range; **Reset Zoom**.
* **ACTIONS** - show/hide all series, export to CSV, save and copy screenshot.
* **PANEL ACTIONS** - move, replace or split the pane.

See :ref:`right_pane_config` for the full configuration panel reference.
