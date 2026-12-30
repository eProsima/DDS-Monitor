.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _topics_panel:

#####################
Topics Panel |Pro|
#####################

The *Topics Panel* is a left sidebar panel with a topic-centered view of the DDS network. It lists
every topic discovered across all active monitors and lets you filter, inspect, and act on topics
without navigating the entity hierarchy.

.. _topics_panel_location:

Accessing the Topics Panel
==============================

Click the |topic_icon| icon, the second one of the :ref:`icon bar <pro_left_sidebar>` on the left edge of the
window. Click it again to hide the sidebar.

.. _topics_panel_layout:

Panel Layout
============

The panel has four areas, from top to bottom.

**Header bar**

A fixed *TOPICS* label marks the panel and is always visible at the top.

**Filter bar**

A text field with a |search| icon lets you filter the topic list by name. Typing any text hides topics
whose names do not contain that string. The filter is case-insensitive and applies instantly as you type.
Clearing the field restores the full list. When the filter is active and no topics match, the list shows
a *No topics match filter* notice. When no topics have been discovered at all, it shows *No topics
discovered*.

**Topic list**

The main scrollable area lists every discovered topic as a row. Each row shows the topic name on the left
and the IDL type name in a smaller, muted font on the right. Both horizontal and vertical scrollbars
appear when the content overflows the panel width.

**Instances**

Selecting a topic lists its :ref:`instances <topics_panel_instances>` under the topic list.

.. _topics_panel_expand:

.. thumbnail:: /rst/figures/screenshots/topics_panel_pro.png
    :align: center
    :width: 400px

Expanding Topics
================

Clicking a topic row toggles it open or closed. A small arrow chevron on the left of each row indicates
the current state, pointing right when collapsed and downward when expanded.

When a topic is expanded, the rows below it show the fields parsed from the topic's IDL type definition.
Each field row is indented according to its nesting depth. Struct fields that contain children show their
own chevron and can be expanded further, up to a maximum of three nesting levels. Leaf fields show their
field name on the left and the IDL type in a small muted label on the right.

.. _topics_panel_fields:

Field Rows
==========

Scalar leaf fields can be dragged onto an existing chart or Data Table:

* **Drag to a Time Series Topic Chart** to plot a numeric field in an open
  :ref:`Time Series Topic Chart <time_series>` pane.
* **Drag to an Event Chart** to track changes in a string, numeric, boolean, or enum field in an
  open :ref:`Event Chart <event_charts>` pane.
* **Drag to a Data Table** to add the field as a column of an open :ref:`Data Table <pro_data_table>`
  pane.

A drag badge shows the field path. Dropping a supported field adds a series. Dropping a non-numeric
field onto a Time Series chart displays a warning. In live mode, the field and chart must belong
to the same DDS domain.

For scalar leaf fields, **right-click** opens a context menu with **Plot on Time Series**, which opens a
new :ref:`Time Series Topic Chart <time_series>` for that field directly, and **Plot on Event Chart**,
which opens a new :ref:`Event Chart <event_charts>` with that field.
**Plot on Time Series** is only enabled for numeric and boolean fields.

Struct and array fields cannot be plotted as a whole; expand them to reach their scalar leaf fields.

.. _topics_panel_instances:

Instances of a Topic
====================

Select a topic that has a key to see its :ref:`instances <pro_instance_view>` in the **INSTANCES** section, with
the members of the key, the hash and a dot that shows the state of each one.
The members of a data type that are part of its key have a **@key** mark in the list of fields.

* Type in the search box, or choose a state, to list only some instances.
* Click |key| in the title of the section to open them in an :ref:`Instance View <pro_instance_view>`.
* Right-click an instance to open it in another view or to copy its key.
* Drag an instance onto a Time Series or an Event Chart, and choose the field to plot. The chart then shows
  the samples of that instance only.

Drag the line above the section to resize it, and click |cross| to close it.

.. _topics_panel_context_actions:

Topic Context Menu
==================

Right-clicking any topic row opens a context menu with the following actions:

* **Change alias** opens a dialog to assign a custom display name to the topic.
* **View problems** opens the :ref:`Alerts Dashboard <pro_alerts_dashboard>` with the alerts of this topic.
* **Show in Data Types** selects the data type of the topic in the
  :ref:`Data Types Panel <pro_data_types_panel>`.
* **Set alert** opens the :ref:`alert editor <pro_alert_configuration_panel>` for this topic.
* **Open Architecture View** opens the :ref:`Architecture View <pro_architecture_view>` of this topic.
* **Open Instance View** opens the :ref:`Instance View <pro_instance_view>` of this topic. It is disabled for a
  topic without a key.
* **Open Topic Chart** opens a :ref:`Topic Chart <topic_charts>` and asks which field of the topic to plot. It is
  disabled for built-in and statistics Fast DDS topics.
* **Open Topic Spy** opens a :ref:`Topic Spy <dockable_spy_pane>` that reads this topic. It is disabled for
  built-in Fast DDS topics.
* **Open Data Table** opens a :ref:`Data Table <pro_data_table>` that reads this topic.
* **Open Image Display** opens an :ref:`Image Display <image_pane>` of this topic. It is only shown for topics whose
  type is recognized as an image or has a custom image mapping.
* **Open Topic Type (IDL)** opens a :ref:`Topic Type (IDL) <dockable_idl_pane>` pane with the full definition of the
  data type.
* **Open Topic Publisher** opens a :ref:`Topic Publisher <publisher_pane>` for this topic. It is disabled for
  built-in and statistics Fast DDS topics.

.. _topics_panel_domain_filter:

Multiple Monitors
=================

When more than one monitor is active (see :ref:`multiple_monitors`), the Topics Panel shows topics from
all of them together. The domain identifier shown after the topic name and passed to any opened pane
identifies which monitor the topic belongs to, so actions such as Spy or Chart always target the correct
DDS environment even when the same topic name appears in more than one domain.
