.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _xy_charts:

#################
XY Charts |Pro|
#################

An *XY Chart* (also called a *phase plot* or *scatter chart*) plots the relationship between two numeric
fields extracted from live DDS topic samples.
Unlike a Time Series Topic Chart, whose X axis is always time, both axes of an XY Chart are value axes: the X
axis is driven by one numeric field and the Y axis by another.
New data points appear in real time as samples arrive from the monitored DDS network.

Multiple series can be plotted in the same XY Chart pane. Each series independently sources its X and Y
values, and the two values may come from the same topic or from different topics within the same DDS domain,
or from a :ref:`Custom Series <custom_series_panel>`.
Fields that are integers, floats, or doubles can be plotted. Struct and array fields are not plotted
directly but can be expanded to reach their numeric leaf fields.

.. thumbnail:: /rst/figures/screenshots/xy_pro.png
    :align: center

.. _xy_charts_creating:

Opening an XY Chart
===================

There are several ways to open a new XY Chart pane:

* Use **Add → Topic Chart** in the application menu bar and select **XY Chart** from the **PLOT MODE** dropdown.

* Click **+** at the end of the tab strip and choose the |topic_chart| **Topic Chart** card. When the chart opens,
  select **XY Chart** from the **PLOT MODE** dropdown in the configuration panel.

* Click the three-dots button in the header of any existing pane to open the split menu, then choose
  **Split right** or **Split down** and select **Topic Chart** to open a new chart alongside the current
  pane, or choose **Replace panel** to replace the current pane with an XY Chart.

.. _xy_charts_series:

Managing Series
===============

**Adding a series:**

Click **Add XY Series** in the **SERIES** section to expand the series creation form.
For each new series, select:

* Under **X AXIS**, the source of the X values: a **Topic Field** (a topic and its numeric
  **X Field**) or a **Custom Series**.
* Under **Y AXIS**, the source of the Y values in the same way (**Y Field** or **Custom Series**).
  **Same as X topic** reuses the X topic.
* Under **X INSTANCE** and **Y INSTANCE**, for a topic with a key, the :ref:`instance <pro_instance_view>` whose
  samples the axis takes, or **All samples**. Each axis has its own, so you can plot one instance against another.
* Under **PLOT POINT**, which axis update actually plots a point:

  * **Every Update** (default) plots a point whenever either axis updates, pairing it with
    whatever value the other axis currently holds. If X and Y update at different rates - for
    example, when one side is a custom series, or X and Y come from different topics - this can
    make the chart look like "stairs".
  * **On X Update** plots a point only when the X value updates, paired with the Y axis'
    current value.
  * **On Y Update** plots a point only when the Y value updates, paired with the X axis'
    current value.

  This is fixed when the series is created, like its X and Y fields.

Click **Add XY Series** to confirm. The picker stays open so you can add more series without reopening
it. Click the toggle button again to collapse it.

.. note::

    With the default **Every Update** plot point, a data point is produced whenever a sample arrives
    that contains both a valid X value and a valid Y value. When X and Y come from different topics,
    the monitor pairs each new X sample with the most recent Y sample (and vice versa), so plotted
    points always reflect the latest paired values at the time of arrival.

.. note::

    Fields only appear in the picker after the first sample has arrived on the selected topic.
    If the field list is empty, wait for traffic on that topic or verify that the topic is being published.

A custom series axis plots the numbers its formula returns, and booleans as 1 or 0. While it returns
text, no point is plotted for that series and its legend entry shows ``(non-numeric)``.

**Editing a series:**

Right-clicking a series entry in the legend opens a context menu with the following options:

* **Rename series** opens a dialog to give the series a custom display name shown in the legend.
* **Change color** opens a color picker to assign a custom scatter marker color.
* **Hide series** / **Display series** toggles the series visibility on the chart without removing it.
* **Set max data points** sets how many recent data points this series retains in the rolling buffer.
* **Remove series** removes the series from the chart permanently.

The same options are available from the **SERIES** section of the :ref:`right_pane_config` sidebar, where
each series has a row with a color swatch, rename, visibility toggle, and remove button.

**Bulk actions:**

The **ACTIONS** section of the :ref:`right_pane_config` sidebar provides:

* **Show All Series** makes every hidden series visible at once.
* **Hide All Series** hides all series without removing them.
* **Clear Chart** removes all series and resets the chart.

.. _xy_charts_controls:

Chart Header Controls
=====================

The chart header has these buttons, from left to right:

* |resize| **Reset View** returns both axes to their auto-fit range calculated from the current data.

* |legend_fill| **Show Legend** / |legend| **Hide Legend** shows or hides the legend listing all active series and their colors.

* |pause| / |play| **Lock / Resume chart scroll** locks both the X and Y axes together so the chart stops
  auto-scrolling, leaving the view fixed while data keeps flowing in. The button shows |pause| while at
  least one axis is still auto-scrolling and switches to |play| once both are locked; clicking it again
  unlocks both axes and resumes auto-scroll. Data reception is unaffected; to pause ingestion use the
  **Running** toggle in the sidebar.

* |question| **Help** opens a contextual help panel showing a brief description of XY Charts, usage tips,
  and a link to this documentation page.

* |expand_square| / |collapse_square| maximizes or minimizes the pane; click again to restore the previous layout.

* |gear| **Chart settings** opens the :ref:`right_pane_config` sidebar for this chart.

* The three-dots button opens the split menu to open a new pane to the right or below the current one.

* |cross| **Close** closes the pane.

.. _xy_charts_interaction:

Interactive Chart Controls
==========================

The chart area supports these mouse and keyboard interactions:

* **Click on a data point** to show its exact (X, Y) value.
* **Scroll wheel** to zoom the X axis in and out.
* **Ctrl + scroll wheel** to zoom the Y axis in and out.
* **Shift + drag** to zoom into a selected area.
* **Ctrl + click and drag** to scroll (pan) the axes without zooming.

.. _xy_charts_config:

Right-Side Configuration Panel
===============================

Opening the :ref:`right_pane_config` sidebar for an XY Chart (via the |gear| button) shows the
following sections:

* **PLOT MODE** - a dropdown with **Time Series**, **Event Chart**, and **XY Chart**. Selecting
  another mode asks for confirmation when the chart has series: **Switch** changes the chart and removes them, and
  **Keep** leaves it as it was.
* **SCOPE** and **MONITOR** - the monitor of the chart. Choose another and click **Apply monitor** to change it.
* **CHART NAME** - rename the chart title shown in the pane header.
* **DISPLAY** - toggles for legend, connecting lines, and running (pause/resume ingestion), and the
  **Max points** setting.
* **SERIES** - list of active series with per-series controls; **Add XY Series** button to expand the
  inline series creation form (**PLOT POINT**, **X AXIS**, **Y AXIS**).
* **AXES** - lock Y axis or X axis to a fixed range; **Reset Zoom**.
* **ACTIONS** - show/hide all series, clear chart, save and copy screenshot.
* **PANEL ACTIONS** - move, replace or split the pane.

See :ref:`right_pane_config` for the full configuration panel reference.
