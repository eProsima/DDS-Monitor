.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _pro_initialize_monitoring:

#####################
Initialize Monitoring
#####################

.. _pro_start_screen:

Start Screen
============

*DDS Monitor Pro* opens on the start screen shown below.

.. thumbnail:: /rst/figures/screenshots/main_pro.png
    :align: center

The start screen offers these ways to begin:

* |play| **Start Monitoring** - monitors a DDS Domain. It opens the **Initialize Monitor** dialog
  (see :ref:`pro_initialize_dialogs`). Pressing **Enter** does the same.
* |host| **Discovery Server** - opens the **Initialize Discovery Server Monitor** dialog.
* |idl| **XML Profile** - opens the **Initialize Monitor with DDS XML Profile** dialog.
* |film| **Open Recording** - opens a recorded session (an ``.mcap`` or SQLite ``.db`` file) instead of a live
  system. See :ref:`offline_mode`.
* |file_up| **Load Workspace** - loads a saved :ref:`workspace <workspace>`.

When the window is too narrow for the labels, the four secondary buttons show only their icons, and the label
appears as a tooltip.

.. _pro_start_screen_recent:

Recent workspaces
-----------------

When you have saved or loaded workspaces before, **Load Workspace** opens a menu with the most recent ones,
newest first.
Each entry shows the file name followed by its folder in parentheses.
Workspaces saved while a recording was open are marked ``[Offline]``.
Click an entry to load that workspace: a live workspace starts its monitors, and an offline workspace opens
its recording in this window.
Click **Browse...** at the end of the menu to choose any other workspace file.
When there are no recent workspaces, **Load Workspace** opens the file dialog directly.
See :ref:`pro_recent_workspaces` for how the list is kept.

.. figure:: /rst/figures/screenshots/start_screen_recent_workspaces_pro.png
    :align: center

.. _pro_initialize_dialogs:

Start a Monitor
===============

Select the type of monitoring to perform, as explained in section :ref:`monitor_domain`.
The screenshot below shows the dialog box used to start monitoring a DDS Domain.

.. figure:: /rst/figures/screenshots/init-monitor_pro.png
    :align: center

*DDS Monitor Pro* supports several active monitors at the same time.
Each monitor works independently on its own DDS domain or Discovery Server network.
See :ref:`multiple_monitors` for details on opening and managing several monitors side by side.

.. _dockable_panes:
.. _dockable_panes_layout:
.. _dockable_panes_splitting:

Dockable Pane Workspace |Pro|
=============================

In *DDS Monitor Pro*, every visualization and inspection view lives in a dockable pane.
Statistics charts, topic charts, Data Tables, spy panes, IDL panes, image panes, and publisher panes can be
arranged side by side in a configurable split layout.
You can resize, split, and close panes at any time.

The main content area of each monitor tab is a grid where each cell holds one pane.
A single monitor tab supports up to **six panes** open at the same time.

To add a pane next to an existing one, click the three-dots button in any pane header, choose
**Split right**, **Split down** or **Replace panel**, and select the view type to open.
To resize, drag the divider between any two adjacent panes.
The layout adjusts automatically whenever a pane is added or closed.

.. _theming:
.. _theming_switching:
.. _theming_coverage:

Dark Mode |Pro|
===============

*DDS Monitor Pro* has two themes: **Light** and **Dark**.
When you switch themes, every part of the application updates instantly (panels, charts, dialogs,
icons, controls, and the menu bar) without a restart.

To switch themes, open **View → Theme** and choose **System**, **Light** or **Dark**.
Only one of the three can be checked at a time, and the active theme shows a checkmark.
**System** follows the light or dark setting of the operating system, also when it changes while the
monitor runs. This is the default.

.. thumbnail:: /rst/figures/screenshots/main_dark_pro.png
    :align: center

The selected theme is saved in the :ref:`workspace file <workspace>` and restored when the workspace is loaded.
If no workspace has been saved yet, the application follows the operating system color scheme:
it starts in Dark mode on systems that report a dark scheme, and in Light mode otherwise.

The theme is applied across all components:

- **Panels and sidebars** - backgrounds, text, row hover states, scrollbars, and dividers.
- **Charts** - backgrounds, axis labels, grid lines, and legend text.
  Chart series colors come from a fixed palette that is the same in both themes.
- :ref:`Domain View <pro_domain_graph>` - node and edge colors adapt, and so do the entity status icons.
- **Dialogs** - all dialogs, wizards, and alert/alias forms use the active palette.
- **Controls** - buttons, inputs, toggles, sliders, and scroll bars are consistently themed.
- **Icons** - automatically switch between dark and light stroke variants.
- **Title bar and menu bar** - the custom title bar and window controls follow the active palette.

.. _multiple_monitors:
.. _multiple_monitors_types:

Multiple Monitor Support |Pro|
==============================

*DDS Monitor Pro* lets you run several monitors at the same time within a single workspace.
Each monitor connects to its own DDS environment.
You can switch between monitors, open panes from different monitors at once, or add new monitors at
any time during a session.

The open-source edition supports only one active monitor at a time.
The Pro edition removes that limit, which helps in deployments where you must observe more than one
DDS environment at once.

When creating a new monitor, choose one of three initialization modes:

* **DDS Domain** - the monitor joins a DDS Domain identified by its domain ID.
  Every DDS entity in that domain becomes visible in the Explorer panels.

* **Discovery Server** - the monitor connects to a Discovery Server using a locator (address and
  port). Use this mode when the DDS network relies on the Discovery Server paradigm rather than
  Simple Discovery.

* **XML Profile** - the monitor reads its configuration from an XML profile file. Use this mode when
  the DDS environment requires specific QoS policies or transport settings defined outside the
  application.

See :ref:`pro_initialize_monitoring` for the full initialization procedure and
:ref:`monitor_domain` for further details on each mode.

.. _pro_stop_monitoring:

Stop a Monitor |Pro|
====================

**File → Stop Monitor** lists every monitor running.
Choose one to stop it. The other monitors keep running.

The panes of the stopped monitor stay open and show *Monitoring stopped*: they no longer receive data.
Open the pane's Panel Configuration to point it at another monitor, or replace the pane.
The stopped monitor is also removed from the workspace, so it is not started again the next time you save
and load the workspace.

**Stop Monitor** is disabled when no monitor is running and while a recording is open.

Left Sidebar
============

The left sidebar contains nine panels:

- :ref:`Explorer Panel <pro_left_panel>` - shows all entities discovered by the monitor in collapsible,
  interactive lists.
- :ref:`Topics Panel <topics_panel>` |Pro| - topic-centered view with filtering, field trees, and
  direct actions on any topic.
- :ref:`Data Types Panel <pro_data_types_panel>` |Pro| - the data types of each domain, discovered or registered,
  and their conflicts.
- :ref:`Custom Series Panel <custom_series_panel>` |Pro| - define, edit, and manage user-defined data
  series computed from a JavaScript formula.
- :ref:`Enable / Disable Statistics Panel <statistics_readers_panel>` |Pro| - control which statistics
  DataReaders are active, so only the statistics you need are collected.
- :ref:`Recording Panel <pro_recording>` |Pro| - record the system to files, with saved recording configurations,
  each one ready to start a recording.
- :ref:`Alerts Panel <pro_alerts_panel>` - the built-in alerts and the ones you create, and the editor
  of each alert.
- :ref:`Monitor Status Panel <pro_status_panel>` - shows entity counts, active domains, and the event
  log.
- :ref:`Issues Panel <pro_issues_panel>` - lists error events reported by the application.

Status Bar
==========

The :ref:`status bar <pro_status_bar>` at the bottom of the window shows what is being monitored, how many alerts are
active of each severity, and the number of participants, DataWriters, DataReaders and topics.
Click the alert counters to open the :ref:`Alerts Dashboard <pro_alerts_dashboard>`.

.. _pro_main_window:

Main Panel Views |Pro|
======================

The central panel hosts multiple tabs with different views.

.. figure:: /rst/figures/screenshots/main_panel_pro.png
    :align: center

A new tab shows a card for each view: click one to open it. You can also open any of them from the
:ref:`Add menu <pro_add_menu>`:

- :ref:`Domain View <pro_domain_graph>` - interactive graph showing all DDS entities in a domain and
  the connections between DataWriters and DataReaders through their shared topics.
- :ref:`Architecture View <pro_architecture_view>` |Pro| - which DataWriters and DataReaders publish and
  subscribe each topic.
- :ref:`Instance View <pro_instance_view>` |Pro| - the instances of a topic with a key, and their state.
- :ref:`Alerts Dashboard <pro_alerts_dashboard>` |Pro| - what the alerts raised, with its history.
- :ref:`Statistics Charts <pro_chart_view>` - plots pre-computed DDS metrics (latency, throughput,
  packet counts) over a configurable time range, historical or real-time.
- :ref:`Topic Chart <time_series>` |Pro| - plots raw numeric values from any DDS topic against
  time or another topic field, updated live; supports multiple series, Event Charts and XY scatter mode.
- :ref:`Topic Spy <dockable_spy_pane>` - shows each incoming DDS topic sample as an
  expandable field tree in real time.
- :ref:`Data Table <pro_data_table>` |Pro| - the samples of topics as rows.
- :ref:`Image Display <image_pane>` |Pro| - renders live image data from a DDS topic directly
  inside the monitor.
- :ref:`Topic Type (IDL) <dockable_idl_pane>` - the IDL of the data type of a topic.
- :ref:`Type Registration <register_type>` |Pro| - register a data type from its IDL.
- :ref:`Topic Publisher <publisher_pane>` |Pro| - compose and publish DDS samples on any discovered
  topic using a form generated from the topic's dynamic type.

.. _pro_workspace_tabs:

Tabs
====

Every view opens in a tab. A tab holds up to 6 panes, a :ref:`view group <pro_view_groups>` up to 15 tabs, and a
window up to 60 tabs.

* Click |plus| **New tab** at the end of the tab strip to open a new tab. The button disappears when the
  view group has 15 tabs. A new tab shows a card for each view: click one to open it in the tab.
* Drag a tab sideways to move it. A blue bar shows where it will land.
* Right-click a tab and choose **Rename tab** to give it a name of up to 50 characters, or **Close tab** to
  close it.
* Click the |cross| button of a tab (on the current tab, or on any tab under the mouse), click the tab with
  the middle mouse button, or press **Ctrl+W** to close the current tab.
  Closing the last tab leaves a new, empty tab.
* Press **Ctrl+Shift+T** to open the last tab or group you closed again, up to the last five.
* Press **Ctrl+Tab** and **Ctrl+Shift+Tab** to go to the next and previous tab.
* Right-click a tab and choose **Export tab...** to save it to a file, which **File → Import Views...** opens in
  another session.

.. _pro_view_groups:

View Groups |Pro|
=================

A *view group* gathers related tabs, such as the ones of one robot or one subsystem. The tab strip shows the tabs of
one group at a time.

.. figure:: /rst/figures/screenshots/view_groups_pro.png
    :align: center

* Click |new_view_group| **New view group** at the right end of the tab strip and give the group a name. You can also
  right-click a tab and choose **Move to group → New group...**.
* With two or more groups, a row above the tabs shows them. Click a group to see its tabs.
* Right-click a tab and choose **Move to group** to move it to another group.
* Right-click a group to rename it, open a tab in it, move it left or right, **Ungroup** it (its tabs stay open),
  export it to a file or close it with its tabs.
* Press **Ctrl+Alt+PgUp** and **Ctrl+Alt+PgDn** to go to the previous and next group.

:ref:`Workspaces <workspace>` keep the groups.
