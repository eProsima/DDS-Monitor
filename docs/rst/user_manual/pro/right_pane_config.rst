.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _right_pane_config:

###################################
Right-Side Pane Configuration |Pro|
###################################

The *Right-Side Pane Configuration* panel is a sidebar that slides in from the right edge of the
workspace.
Every pane has one. Use it to choose what a new pane shows, and to change the settings of the panes that are
open.

.. _right_pane_config_opening:

Opening the Panel
=================

Open the configuration panel in any of these ways:

* Click the |gear| button in the header of any existing pane to open the panel configured for that pane.
* Open a view from **Add**, from the cards of a new tab, or from the |three_dots_menu| menu of a pane. The new
  pane opens with its configuration panel, ready to choose what it shows.

To close the panel, click the **✕** button in its header.

.. _right_pane_config_layout:

Panel Layout
============

The panel has a fixed header at the top that is always visible when a pane is selected or a creation
flow is active.

**Header bar**

Shows the label *PANEL CONFIGURATION* and a close button on the right.

Below the header, the content area shows the configuration form specific to the open pane type and its
current mode.

.. _right_pane_config_modes:

Creation vs. Configuration Mode
================================

A pane that does not show anything yet has a panel headed **NEW**, such as **NEW TOPIC SPY**. Choose the
monitor, the topic and the rest of what it needs, and click the button at the end, such as **Open topic** or
**Open chart**. **Cancel** closes the pane. When only one domain is monitored, it is already chosen.
A :ref:`Topic Chart <topic_charts>` and a :ref:`Data Table <pro_data_table>` open empty, without this step: add
their series and columns in the panel. The figure shows the panel of a new Topic Chart.

.. figure:: /rst/figures/screenshots/config_new_topic_chart_pro.png
    :align: center
    :width: 330px

Once the pane is open, the panel shows its settings.
Most of them apply as soon as you change them. The ones that change what the pane shows apply when you click the
button under them: **Apply monitor**, **Apply topic** or **Apply settings**. Changing the monitor or the
settings of a chart removes its series.

.. _pro_right_pane_config_common:

Common Sections
===============

These sections are the same in every pane that has them:

* **SCOPE** - the topic, the monitor and the data type that the pane shows now.
* **MONITOR** and **TOPIC** - what to show instead. Type in the filter to find a topic.
* **PANEL ACTIONS** - what to do with the pane. The |three_dots_menu| menu of its title bar has the same
  actions:

  * **Move to tab** moves the pane to another tab, or to a new one.
  * **Split right** (:kbd:`Ctrl+Shift+E`) and **Split down** (:kbd:`Ctrl+Shift+O`) open another view next to it.
  * **Replace panel** shows another view in its place.

.. _right_pane_config_by_type:

Configuration by Pane Type
===========================

Each pane type shows a different set of sections in the configuration panel. The page of each pane
documents its sections in detail; the summaries below link to those pages.

.. _statistics_chart_config:

Statistics Chart
----------------

See :ref:`pro_chart_view` for the full statistics chart documentation.

The configuration panel for a statistics chart covers:

* Chart name editing.
* **PANE SETTINGS**: the chart type and the data kind (plus the time range for historical charts), applied
  together with **Apply settings**.
* Series list with per-series controls for label, color, visibility, max data points, and removal.
* An inline add-series form with entity and statistic selection.
* Time window, and X-axis and Y-axis locking with explicit minimum and maximum.
* Display toggles for the legend and data points, plus the update period and maximum data points for
  real-time charts.
* Pause/resume toggle.
* Actions with show and hide, and screenshot options.

.. figure:: /rst/figures/screenshots/config_stats_pro.png
    :align: center
    :width: 330px

.. _image-pane:

Image Display
-------------

See :ref:`image_pane` for the full image pane documentation.

The configuration panel for an image pane covers:

* **MONITOR** and **TOPIC**, which lists only the topics with images, applied with **Apply topic**.
* A **CUSTOM IMAGE TOPICS** section to map a non-standard topic as an image (see
  :ref:`image_pane_custom_topic`).
* A **PLAYBACK** toggle to start or stop the frame stream.
* A read-only **STATUS** indicator (Streaming, Waiting for frames, Paused, or Error).
* A **LAST ERROR** section visible only when a decode error has occurred.
* A **FRAME INFO** section showing resolution, encoding, and frame count once frames arrive.
* Actions with screenshot options.

.. figure:: /rst/figures/screenshots/config_image_pro.png
    :align: center
    :width: 330px

.. _spy-pane:

Topic Spy
---------

See :ref:`dockable_spy_pane` for the full spy pane documentation.

The configuration panel for a spy pane covers:

* **MONITOR** and **TOPIC**, applied with **Apply topic**.
* **INSTANCES**, for a topic with a key: the :ref:`instances <pro_instance_view>` whose samples are shown.
* **TRAFFIC**: the samples received, their rate and the time since the last one.
* Playback toggle to start or stop the live data feed.
* Actions to expand or collapse the sample tree, clear it, and copy the last sample as JSON.

.. figure:: /rst/figures/screenshots/config_spy_pro.png
    :align: center
    :width: 330px

Time Series Topic Chart
-----------------------

See :ref:`topic_charts` for the full topic chart documentation.

The configuration panel for a topic chart covers:

* The **PLOT MODE** dropdown for choosing Time Series, Event Chart, or XY Chart.
* Monitor selection, applied with **Apply monitor**.
* Chart name editing.
* Series list with per-series controls for label, color, visibility, max data points, and removal.
* An inline add-series form with topic, :ref:`instance <pro_instance_view>` and numeric field selection. Click
  **Add Series** to expand it. Select a topic, wait for the first sample to arrive so fields are populated, then
  pick a field and confirm with **Add Series** or double-click the field.
* Time window, and X-axis and Y-axis locking with explicit minimum and maximum.
* Display toggles for the legend, data points, and the running (pause/resume) mode, plus the maximum
  data points.
* Actions with show and hide, and screenshot options.

.. figure:: /rst/figures/screenshots/config_topic_pro.png
    :align: center
    :width: 330px

.. _right_pane_config_event_charts:

Event Charts
------------

See :ref:`event_charts` for the full event chart documentation.

The configuration panel for an event chart covers:

* The **PLOT MODE** dropdown for choosing Time Series, Event Chart, or XY Chart.
* Monitor selection, applied with **Apply monitor** (live mode only).
* Chart name editing.
* Series list with per-series controls for label, visibility, max data points (live mode only),
  and removal.
* An inline add-series form with topic, instance and scalar field selection, or a custom series.
  Click **Add Series** to expand it. Select a topic, then pick a field and confirm with **Add Series**
  or double-click the field. In live mode, fields are populated after the first sample arrives. In offline
  mode, a series with more than 500 change events opens the **Select change events** dialog first.
* Time window and X-axis locking with explicit minimum and maximum (live mode only).
* Display toggles for the legend and the running (pause/resume) mode, and the maximum number of change
  events per series, up to 500 (live mode only).
* Actions with show and hide, and screenshot options.

.. figure:: /rst/figures/screenshots/config_event_pro.png
    :align: center
    :width: 330px

XY Topic Charts
---------------

See :ref:`xy_charts` for the full XY charts documentation.

The configuration panel for XY charts covers:

* The **PLOT MODE** dropdown for choosing Time Series, Event Chart, or XY Chart.
* Monitor selection, applied with **Apply monitor**.
* Chart name editing.
* Series list with per-series controls for label, color, visibility, max data points, and removal.
* An inline add-series form for selecting an X topic and field and a Y topic and field independently.
  Click **Add XY Series** to expand it. X and Y values may come from the same or different topics
  or instances.
* X-axis and Y-axis locking with explicit minimum and maximum.
* Display toggles for the legend, connecting lines, and the running (pause/resume) mode, plus the
  maximum data points.
* Actions with show and hide, and screenshot options.

.. figure:: /rst/figures/screenshots/config_xy_pro.png
    :align: center
    :width: 330px

.. _publisher-pane:

Topic Publisher
---------------

See :ref:`publisher_pane` for the full publisher pane documentation.

The configuration panel for a publisher pane covers:

* **MONITOR**, **DATA TYPE** and **TOPIC NAME**, applied with **Apply topic**. The form of the pane then shows the
  fields of the new data type.
* **STATUS**: whether the publisher is active, and the number of samples sent.
* A **CONTINUOUS** section with a **Publish continuously** toggle and an **Interval** spin box in
  milliseconds (minimum 50 ms).
* An **ACTIONS** section with **Publish once**, **Reset**, and **Randomize** buttons.

.. figure:: /rst/figures/screenshots/config_publish_pro.png
    :align: center
    :width: 330px

.. _idl-pane:

Topic Type (IDL)
----------------

See :ref:`dockable_idl_pane` for the full IDL pane documentation.

The configuration panel for an IDL pane covers:

* **MONITOR** and **TOPIC**, applied with **Apply topic**.
* A **DISPLAY** toggle for ROS 2 demangling.
* Actions to copy and select the IDL.

.. figure:: /rst/figures/screenshots/config_idl_pro.png
    :align: center
    :width: 330px

.. _pro_right_pane_config_data_table:

Data Table
----------

See :ref:`pro_data_table` for the full Data Table documentation, and :ref:`pro_data_table_config` for each section
of this panel.

A Data Table has no creation form: it opens with this panel, where you add its topics and columns.
The configuration panel for a Data Table covers:

* **TABLE NAME**: the name shown in the title bar of the pane.
* **DISPLAY**: a toggle to show the timestamps in local time instead of UTC, and the maximum number and size of the
  samples that a live table keeps.
* **COLUMNS**: the columns of the table. Drag a column by its handle to move it, click |eye| to hide it or show it
  again, and click |delete| to remove it.
* **ADD COLUMNS**, opened with **Add Columns**: the members of a topic, the fields of the sample itself, such as its
  writer, and the custom series. For a topic with a key, choose one of its :ref:`instances <pro_instance_view>` to
  list only its samples.
* **FILTERS**: conditions on the value of a column, to list only the samples that meet them.
* Actions to show, hide and space the columns, clear the table, and export its rows to a CSV file.

In the figure, the table lists the topic *RobotStatus*. It has the **Timestamp** and **Topic** columns and five members
of the topic, and **ADD COLUMNS** is open to add more.

.. figure:: /rst/figures/screenshots/data_table_config_pro.png
    :align: center
    :width: 330px

.. _pro_right_pane_config_instances:

Instance View
-------------

See :ref:`pro_instance_view` for the full Instance View documentation.

The configuration panel for an Instance View covers:

* **MONITOR** and **TOPIC**, applied with **Apply & Reset Topic**. Choose a topic with a key: the others have no
  instances.
* **INSTANCE LABEL**: how an instance is named, with its **Full key**, with its **Hash only** or with **One key field**.
* **TABLE COLUMNS**: the columns of the table. Drag a column by its handle to move it, and click |eye| to hide it.
* Actions to show or hide all the columns, and to export the table to a CSV file.

In the figure, the view lists the instances of the topic *Square*, whose key is ``color``. The **Samples** and
**Last update** columns are hidden, as they are by default.

.. figure:: /rst/figures/screenshots/config_instances_pro.png
    :align: center
    :width: 330px

.. _pro_right_pane_config_alerts:

Alerts Dashboard
----------------

See :ref:`pro_alerts_dashboard` for the full Alerts Dashboard documentation.

The configuration panel for an Alerts Dashboard covers:

* **COLUMNS**: the columns of the table. Drag a column by its handle to move it, and click |delete| to remove it. To
  add one that is not shown, choose it in the list and click **Add column**.
* **FILTERS**: show only the alerts of some entities. Choose the kind of entity, such as **Participants** or
  **Topics**, check the entities and click **Add filter**.
* **ALERTS**: the alerts that the dashboard lists, with yours under **My alerts** and the
  :ref:`built-in ones <pro_alerts_builtin>` under **Built-in alerts**. Clear an alert to leave out what it raised. The
  alert itself stays on.
* An action to export the table to a CSV or JSON file.

In the figure, the **Host** column is the only one not shown, no filter is added, and all the built-in alerts are
listed.

.. figure:: /rst/figures/screenshots/config_alerts_pro.png
    :align: center
    :width: 330px

.. _pro_right_pane_config_type_registration:

Type Registration
-----------------

See :ref:`register_type` for the full Type Registration documentation.

The IDL source, the type name and the domains are all set inside the pane, so the configuration panel only has
**PANEL ACTIONS**: move the pane to another tab, open another view next to it, or show another view in its place (see
:ref:`pro_right_pane_config_common`).

.. figure:: /rst/figures/screenshots/config_register_type_pro.png
    :align: center
    :width: 330px

.. _pro_right_pane_config_architecture:

Architecture View
-----------------

An Architecture View tab, which shows which DataReaders receive from which DataWriters of one topic,
uses the panel to choose that topic (see :ref:`pro_architecture_view_opening`). The panel is headed
**NEW ARCHITECTURE VIEW** until a topic is chosen, and **ARCHITECTURE VIEW** afterwards:

* **SCOPE** - the current topic and its monitor.
* **MONITOR** (live only) - the monitor whose topics are listed.
* **TOPIC** - the topic to show. Only the topics of the selected monitor, or of the recording in offline
  mode, are listed.
* **ACTIONS** - **Open topic**, which becomes **Apply topic** once the view shows a topic (it also
  clears the selected pair), and **Cancel**.

.. figure:: /rst/figures/screenshots/config_architecture_pro.png
    :align: center
    :width: 330px

.. _domain-graph:

Domain View
-----------

The panel of a Domain View chooses the monitor (with **Apply monitor**) and which entities the graph shows.
Checking or clearing an entity applies at once.

See :ref:`pro_domain_view` for the full Domain View documentation.

The panel lists all entities discovered in the domain, grouped into seven collapsible sections:
**TOPICS**, **HOSTS**, **USERS**, **PROCESSES**, **PARTICIPANTS**, **DATAWRITERS**, and **DATAREADERS**.
Each section shows the alias of every discovered entity of that kind alongside a checkbox and a
visible/total count in the section header.

.. figure:: /rst/figures/screenshots/config_domain_pro.png
    :align: center
    :width: 330px

The panel covers:

* A **search field** at the top that filters all sections simultaneously. Sections with no matching
  aliases collapse automatically while the filter is active.
* **Per-entity checkboxes** to show or hide individual entities by alias. Unchecked entities are
  removed from the graph but remain listed so they can be restored at any time.
* **Choose instances**, under each topic with a key, to show its :ref:`instances <pro_instance_view>` in the
  graph (see :ref:`pro_domain_view_instances`).

.. note::

   Visibility is controlled by alias, not by internal entity identifier. If two or more entities of
   the same kind share the same alias, toggling that entry hides or shows all entities that carry
   that alias simultaneously.

* **Collapsible sections** that can be expanded or collapsed by clicking the section header.
* An **ACTIONS** section with two bulk buttons:

  * **Show All Entities** - makes every entity of every kind visible.
  * **Hide All Entities** - hides every entity of every kind at once.

When all entities of a given kind are hidden and a new entity of that kind is discovered later (for
example after enabling metatraffic visibility or after a new participant joins), the new entity
inherits the hidden state automatically. If at least one entity of that kind is
visible, newly discovered ones appear visible by default. Manual checkbox selections are preserved
across model refreshes and are never overridden by this rule.

When a topic is focused in the graph, the **TOPICS** section shows that topic as the only one checked.
Checking another topic turns the focus into ordinary visibility settings.

.. _pro_right_pane_config_axes:

Locking the Axes
================

The **AXES** section of a chart sets what part of the data the chart shows.
**Lock Y axis** and **Lock X axis** fix the visible range of that axis, so new data no longer moves it or
changes its scale. Turning a lock on fills its minimum and maximum fields with the current range, which you
can then edit:

* On a time axis, **X min** and **X max** take a local date and time in ``yyyy-MM-dd hh:mm:ss`` format.
  The fields refuse characters that cannot form a valid date and time, so a month 13 or a minute 77
  cannot be typed.
* On a value axis, the fields take a number, with a dot or a comma as the decimal separator.

A value applies when you press **Enter** or leave the field. The **Time window** field of a live chart
applies the same way.
The minimum must be lower than the maximum: a range that is not is not applied, and a message below the
fields says why (for example *X min must be earlier than X max.*) while the fields return to the current
range. The two values are never swapped.

While the X axis of a live chart is locked, its **Time window** field is disabled and shows the span of
the locked range. Turning a lock off lets the axis follow the data again.
The |pause| / |play| button in the pane header locks or unlocks both axes at once. **Reset Zoom**, like
|resize| **Reset View** in the pane header, unlocks both axes and returns them to their default range.
