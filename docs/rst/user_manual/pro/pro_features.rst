.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _pro_features:

######################
DDS Monitor |Pro|
######################

*DDS Monitor Pro* is the commercial edition of *eProsima DDS Monitor*.
It extends the open-source version with more advanced monitoring features, a richer interface, and
tools for production deployments.

.. note::

    This part of the manual describes *DDS Monitor Pro*. The features marked |Pro| are not available in
    *DDS Monitor Basic*.

In addition to the features of *DDS Monitor Basic*, it includes the following Pro features:

* :ref:`Dockable Panes <dockable_panes>` |Pro|: Charts, Topic Spy and Topic Type (IDL) panes open as
  panes you can move and split freely, instead of fixed tab views.

* :ref:`Dark Mode and Theming <theming>` |Pro| with light and dark palettes applied across the whole
  application, including panels, charts, icons, and dialogs.

* :ref:`Multiple Monitor Support <multiple_monitors>` |Pro| to observe several DDS Domains, Discovery
  Servers, or XML-configured environments side by side in the same workspace.

* :ref:`Recording <pro_recording>` |Pro|: record the topics shown in the monitor, or whole domains, to
  MCAP and SQLite files, with reusable
  :ref:`recording configurations <pro_recording_configurations>`.

* :ref:`Offline Mode <offline_mode>` |Pro| for opening a captured DDS recording (MCAP or SQLite) and
  inspecting it with playback controls to scrub, play, pause, loop, and change speed through the
  recorded timeline.

* :ref:`Domain Removal <pro_stop_monitor>` |Pro| to stop monitoring a specific domain at any time, keeping all existing panes and charts open in an inactive state.

* :ref:`Workspace Save and Restore <workspace>` |Pro| to save the full workspace state to a file and
  reload it in a future session, preserving tab layouts, pane configurations, chart settings, alerts,
  and tab order. The start screen lists the :ref:`recent workspaces <pro_recent_workspaces>`.

* :ref:`Architecture View <pro_architecture_view>` |Pro|: which DataWriters and DataReaders of a topic are
  connected, and why a pair is not, with the offered and requested QoS side by side.

* :ref:`Topics Panel <topics_panel>` |Pro|, a topic navigation panel in the left sidebar
  with text filtering, expandable field trees, and context actions for opening Spy or Topic Chart panes.

* :ref:`Custom Series <custom_series_panel>` |Pro| for defining data series computed from a JavaScript
  formula that binds one or more topic fields to variables, then plotting the result on a topic chart.
  They can return numbers, text or booleans.

* :ref:`On-Demand Statistics Readers <statistics_readers_panel>` |Pro| for controlling which
  statistics DataReaders are active, so only the statistics you ask for are collected.

* :ref:`Alerts <pro_alerts_panel>` |Pro| on statistics, topic fields, custom series, discovery and data types, with
  a severity and built-in alerts, and an :ref:`Alerts Dashboard <pro_alerts_dashboard>` with what they raised.

* :ref:`Instance View <pro_instance_view>` |Pro|: list the instances of a topic with a key, such as each robot of a
  fleet, and spy, chart, table or watch one of them on its own.

* :ref:`Data Types Panel <pro_data_types_panel>` |Pro|: the data types of each domain, with the ones that applications
  define in different ways.

* :ref:`View Groups <pro_view_groups>` |Pro| to gather related tabs, and to export them to other sessions.

* :ref:`Status Bar <pro_status_bar>` |Pro| with the active alerts and the number of entities, always visible at the
  bottom of the window.

* :ref:`Data Tables <pro_data_table>` |Pro|: list the samples of one or more topics as rows, with
  sorting, search, filters, sample details and CSV export.

* :ref:`Image Display <image_pane>` |Pro| for rendering live image data from DDS topics inside the
  monitor, with automatic detection of ROS 2 ``sensor_msgs`` and *eProsima Fast DDS* image types, plus
  manual field mapping for arbitrary topics.

* :ref:`Topic Time Series Charts <topic_charts>` |Pro| for plotting live numeric values from any DDS topic as a
  time-series chart, with support for multiple series, field selection, and pause/resume controls.

* :ref:`Event Charts <event_charts>` |Pro| for tracking string, numeric, boolean, and enum values as
  colored intervals in live samples and recordings, with separate field lanes and change navigation.

* :ref:`XY Topic Charts <xy_charts>` |Pro| for plotting two numeric DDS topic fields against each other as a
  real-time scatter chart, for phase-space or correlation analysis of any pair of numeric fields
  within the same DDS domain.

* :ref:`Topic Publisher <publisher_pane>` |Pro| for publishing user-defined samples on any discovered DDS
  topic, with a form built automatically from the topic's dynamic type and support for one-shot and
  continuous publishing.

* :ref:`Type Registration <register_type>` |Pro| for registering a user-supplied data type from its IDL,
  optionally under a custom name, so it can be used for spying, publishing, and charting on topics
  whose type was never discovered on the network.

* :ref:`Right-Side Pane Configuration <right_pane_config>` |Pro| for creating and editing all pane types
  from an inline configuration sidebar, including statistics charts, topic charts, spy panes, IDL panes, and
  image panes, without opening separate dialogs.

* :ref:`AI Assistants <pro_ai_assistants>` |Pro|: an MCP server that lets AI assistants such as
  *Claude Code* or *Codex* inspect the monitored system, explain what they find and open views in the
  monitor for you.
