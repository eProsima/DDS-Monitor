.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _workspace:
.. _workspace_saving:
.. _workspace_restoring:
.. _workspace_what_is_saved:

################################
Workspace Save and Restore |Pro|
################################

*DDS Monitor Pro* can save the complete visual state of a monitoring session to a file and
reload it in a later session, so you can resume where you left off without reconfiguring
monitors, layouts, charts, and alerts.

.. thumbnail:: /rst/figures/screenshots/workspace_pro.png
    :align: center
    :width: 700px

Saving a Workspace
==================

To save the current workspace, do one of the following:

- Click the |save| button at the right end of the tab bar.
- Press **Ctrl+S**.
- Go to **File -> Save Workspace as...**.

**Save Workspace as...** always opens a file dialog to choose the destination folder and file name.
The |save| button and **Ctrl+S** save directly to the current workspace file (the last one saved or
loaded), and only open the file dialog when no workspace file has been chosen yet.
An existing file at the selected path is overwritten.
You can also save the workspace while a recording is open (see :ref:`pro_workspace_offline`).
The workspace is saved as a JSON file with the ``.fdmw`` (*DDS Monitor Workspace*) extension.

Restoring a Workspace
=====================

To load a saved workspace, click **File** in the menu bar and choose **Load Workspace...**

A file dialog opens. Select the ``.fdmw`` file you want to load. The application validates the file before
applying it and shows an error for malformed files. Unknown properties in the file are ignored, so
workspace files from newer versions open in older builds without failing. Values outside valid ranges
are clamped or ignored instead of stopping the load.

When loading, the following data is cleared before the workspace is applied: DDS entity lists, alert
status information, status logs, issues, problems found, and alert messages. Monitors then start
fresh and the rest of the workspace state is rebuilt on top of them.

.. note::

    If a saved workspace references a DDS domain or Discovery Server that is not reachable at load time, that monitor opens in a waiting state and its panes populate as entities are discovered.

Loading a workspace always clears the data the monitor has collected so far.
Entities are found again by type and name instead of by entity ID, because entity IDs change between
runs, so workspaces stay portable across runs.

Loading a workspace stops a recording in progress, so the monitor asks first (see :ref:`pro_stop_recording`).

A workspace saved while a recording was open loads differently: it opens that recording, often in a new window
(see :ref:`pro_workspace_offline`).

.. _pro_recent_workspaces:

Recent Workspaces
=================

Every workspace you save or load goes to the top of the recent workspaces list.
The list keeps the last five live workspaces and the last five saved while a recording was open, which are
marked ``[Offline]``.

The list is in two places:

* **File → Load Recent Workspace**, which shows the full path of each file. While a recording is open, it lists
  only the ``[Offline]`` workspaces.
* **Load Workspace** on the start screen, which shows each file name followed by its folder.

Every *DDS Monitor Pro* window of the same user shares the list.
It is stored in the ``eprosima/dds_monitor.conf`` file of your user configuration folder
(``~/.config/eprosima/dds_monitor.conf`` on Linux), and workspace files do not include it.
A workspace file that has been moved or deleted stays in the list; choosing it shows an error.

.. _pro_workspace_offline:

Workspaces of a Recording
=========================

While a recording is open (see :ref:`offline_mode`), you save and load workspaces as in a live session.
A workspace saved then also stores the recording file, the range loaded and the playback position.
Loading it later opens the recording again, paused where you left it, in the same window or in a new one.

See :ref:`offline_mode_workspaces` for what such a workspace stores, where the monitor looks for the recording,
and which window it opens in.

What Gets Saved
===============

The workspace file stores the complete visual state of the application, grouped as follows.

**Application settings**

* Theme selection (system, light or dark). A workspace without a saved theme follows the operating system
  color scheme.
* Show or hide proxy entities, inactive entities, and metatraffic.
* :ref:`ROS 2 Demangling <ros2_demangling>` state (reverted or applied).
* Toolbar visibility and which buttons are shown in the shortcuts toolbar.
* Left sidebar visibility.
* Alerts polling time and scheduler configuration.
* The active :ref:`statistics readers <statistics_readers_panel>`, so the same statistics are
  collected when the workspace is reloaded.
* The :ref:`recording configurations <pro_recording_configurations>`.

**Left sidebar**

* The selected icon and the active sub-category within it (for example, the Log tab inside
  :ref:`Monitor Status <pro_status_panel>`).
* Width ratio of the left sidebar.
* All configured alert rules.

**Bottom bar**

* Whether the bottom bar is open, collapsed, or fully closed.
* Its height ratio.
* The selected sub-tab (Problems or Alerts).
* The problem that is currently being filtered.

**Main panel**

* All open monitor tabs, the selected tab, and the tab order.
* Each monitor is identified by its type and connection parameters: domain number for regular monitors,
  Discovery Server locator for DS monitors, and the XML profile file path for XML-configured monitors. All
  three monitor types are restored on load.
* Created entity aliases within each :ref:`domain view <pro_domain_view>`.
* Active topic filter applied to each :ref:`domain graph view <pro_domain_graph>`.
* Entity visibility settings (shown/hidden per alias) for each :ref:`domain graph view <pro_domain_graph>`.
* For each :ref:`Architecture View <pro_architecture_view>`: the topic, by name and domain, the selected
  endpoints and the layout.

:ref:`Statistics Charts <pro_chart_view>`

For each statistics chart pane:

* Data kind, time window, update period, and maximum data points.
* For each series: source and target entity (resolved by type and name), statistics kind, label, color,
  visibility, max data points, and whether cumulative mode was active.
* Chart name, legend visibility, pause state, expand state, and whether data points are shown.
* Y-axis settings (and X-axis settings for historic charts).

:ref:`Image Displays <image_pane>`

* The subscribed topic name and domain number.
* Whether the pane was active (streaming) or paused when saved. On load, the pane reconnects by topic
  name and domain, because entity IDs change between runs.
* Any :ref:`custom image topic mappings <image_pane_custom_topic>` defined in the session (the mode
  and the field-path or fixed-value mapping for each configured topic). Mappings are restored globally
  and re-validated against each topic's type when it is next used, so custom-mapped image panes reopen
  correctly even before their topic is rediscovered.

:ref:`Topic Spies <dockable_spy_pane>`

* The subscribed topic and domain.
* Whether the pane was paused or running.

:ref:`Topic Charts <topic_charts>`

For each topic chart pane:

* Plot mode (**Time Series**, **Event Chart**, or **XY Chart**), domain, time window (not used by
  XY Charts), and maximum data points.
* For each series: topic name, field path, max data points, label, color, and visibility. For
  :ref:`XY Charts <xy_charts>`, the X and Y topic and field of each series.
* For :ref:`Event Charts <event_charts>`, each recorded lane's event-range selection. Live interval
  history is collected again when monitoring resumes.
* Chart name, legend visibility, pause state (not for XY Charts), expand state, and whether data
  points are shown (and connecting lines, for XY Charts).
* Axis lock and range: the Y axis for Time Series and XY Charts, and the X axis for Event Charts
  (including a zoomed time range) and XY Charts.

:ref:`Data Tables <pro_data_table>`

* The name, topics, columns, filters, search, sorting and display settings (see
  :ref:`pro_data_table_workspace`).

:ref:`Custom Series <custom_series_panel>`

* All :ref:`custom series <custom_series_panel>` defined in the session, including each series' name,
  its data-source bindings, global variables, and JavaScript formula. Custom series are saved with the
  workspace whether or not they are plotted on any chart. They can also be exported to and imported
  from a separate ``.json`` file, independently of the workspace.

:ref:`Topic Publishers <publisher_pane>`

* The target topic name and domain number. On load, the pane finds the topic again from this pair,
  because entity IDs change between runs.
* The complete map of form values entered by the user, keyed by field path. Values are captured at
  save time, so unpublished edits are kept. The element count of every variable-length sequence and
  map, and the active branch of every union, are also saved, so the form reopens in the same shape.
* The per-field slider minimum and maximum bounds for every numeric scalar field.
* The continuous-mode toggle state and the configured interval in milliseconds.

:ref:`IDL Panes <dockable_idl_pane>`

* The topic name and domain being viewed, so the pane reopens showing the same
  type definition on load.

:ref:`Type Registration Panes <register_type>`

* The IDL contents and the type name it is registered under, so the pane reopens with the same
  definition on load.
* Registered type definitions are also registered again when the workspace is loaded, so
  types registered before saving stay available for spying, publishing, and charting during the
  session, even for topics that are not yet discovered.

:ref:`Pane layouts <dockable_panes>`

* The full split tree for each monitor tab, including the type of every pane, its position, and the
  width and height ratios of all dividers.

The workspace file does not store whether the MCP server is on: loading a workspace neither starts nor stops
the server (see :ref:`pro_ai_assistants_enable`).
