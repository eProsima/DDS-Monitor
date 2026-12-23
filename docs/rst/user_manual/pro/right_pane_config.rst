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
their series and columns in the panel.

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
  * **Replace panel** shows another view in its place.
  * **Split right** (:kbd:`Ctrl+Shift+E`) and **Split down** (:kbd:`Ctrl+Shift+O`) open another view next to it.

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

Headed **DATA TABLE**: **TABLE NAME**, **DISPLAY**, **COLUMNS**, **ADD COLUMNS**, **FILTERS**,
**ACTIONS** and **PANEL ACTIONS**. A Data Table has no creation form: it opens with this panel, where
you add its topics and columns. See :ref:`pro_data_table_config`.

.. _pro_right_pane_config_instances:

Instance View
-------------

Headed **INSTANCE VIEW**: **MONITOR** and **TOPIC**, applied with **Apply & Reset Topic**, **INSTANCE LABEL**,
**TABLE COLUMNS**, **ACTIONS** and **PANEL ACTIONS**. See :ref:`pro_instance_view_config`.

.. _pro_right_pane_config_alerts:

Alerts Dashboard
----------------

Headed **ALERTS DASHBOARD**: **COLUMNS**, **FILTERS**, **ALERTS** and **PANEL ACTIONS**. See
:ref:`pro_alerts_dashboard_config`.

.. _pro_right_pane_config_type_registration:

Type Registration
-----------------

Headed **TYPE REGISTRATION**, the panel only has **PANEL ACTIONS**: the IDL source, the type name, and
the registration are all handled inside the pane. See :ref:`register_type`.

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
