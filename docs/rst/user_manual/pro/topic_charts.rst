.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _topic_charts:

##################
Topic Charts |Pro|
##################

*Topic Charts* plot live data published on any user-defined DDS topic, using the raw values from
incoming samples instead of pre-computed DDS statistics metrics.

Three chart types are available in live monitoring and offline recordings:

* :ref:`Time Series Charts <time_series>` |Pro| plot one or more numeric fields against time as samples
  arrive, with support for multiple series, per-series color and visibility controls, and pause/resume.

* :ref:`Event Charts <event_charts>` |Pro| track string, numeric, boolean, and enum field values as
  colored intervals in separate timeline lanes, with duration tooltips and recorded change navigation.

* :ref:`XY Charts <xy_charts>` |Pro| plot two numeric fields against each other as a real-time scatter
  chart, for phase-space or correlation analysis of any pair of numeric fields within the same
  DDS domain.

.. _topic_charts_plot_mode:

Choose **Time Series**, **Event Chart**, or **XY Chart** from the **PLOT MODE** dropdown in the
:ref:`right_pane_config` sidebar of the chart. **Time Series** is the default.
Selecting a different mode on a chart that has series asks for confirmation: **Switch** changes the chart and
removes its series, and **Keep** leaves it as it was.

.. _topic_charts_fields:

Time Series and XY Charts plot numeric fields (integers, floats, or doubles), as well as
:ref:`Custom Series <custom_series_panel>`. Time Series Charts also take booleans (plotted as 1 or 0)
and enums (plotted by their numeric value). Event Charts also support strings, booleans, and enums.
Struct and array fields cannot be plotted as a whole; expand them to reach their scalar leaf fields.
Dropping a non-numeric field onto a Time Series chart displays a warning; select **Event Chart** to
track its changes.

A custom series can return a number, a text, or a boolean. Event Charts show any of them.
Time Series and XY Charts plot its numbers, and its booleans as 1 or 0. While it returns text, they
plot nothing for it and its legend entry says so.

.. _topic_charts_creating:

Creating a Topic Chart
======================

A new Topic Chart opens empty, as a Time Series, with its configuration panel next to it.
Choose the kind of chart and add its series there.
When several monitors are running, choose first the one the chart reads under **MONITOR** and click **Open chart**.

* **PLOT MODE** - the kind of chart: **Time Series** (the default), **Event Chart**, or **XY Chart**.
* **MONITOR** - the monitor whose topics the chart reads, applied with **Apply monitor**. It is already selected
  when only one monitor is running. Hidden in offline mode.
* **SERIES** - click **Add Series** to choose a topic and a field.

.. _topic_charts_field_prompt:

Charting a Topic or an Instance from Its Menu
---------------------------------------------

You can also start from the data. **Open Topic Chart**, in the menu of a topic, and **Chart this instance**, in the menu
of an :ref:`instance <pro_instance_view>`, open a chart and ask which field to plot. Both menus open from:

* The :ref:`Topics Panel <topics_panel_context_actions>`.
* The :ref:`Domain View <pro_domain_view_menus>`, for its topics and the instances they show.
* The :ref:`Data Types Panel <pro_data_types_details>`, for the topics that use a type.
* The :ref:`Instance View <pro_instance_view_actions>`, for its instances.
* The :ref:`Explorer <pro_logical_panel>`, for the topics of its Logical panel.
* The :ref:`Architecture View <pro_architecture_view>`, by right-clicking its title.

Click a field in the list to plot it, or press :kbd:`Esc` to leave the chart empty.

.. _topic_charts_instances:

Charting One Instance
=====================

On a topic with a key, a field has one value for each :ref:`instance <pro_instance_view>`, such as the position of
each robot. A series can take the samples of all the instances or of one of them:

* When you add the series, choose the instance under the topic. **All samples** takes every one.
* Drag an instance from the :ref:`Topics Panel <topics_panel_instances>` or from an
  :ref:`Instance View <pro_instance_view>` onto a Time Series or an Event Chart, and choose the field.
* Right-click an instance and choose **Chart this instance**, and then the field.

The legend shows the key of the instance after the name of the field, such as ``Square / x [color=BLUE]``.

.. _topic_charts_reading:

Reading the Samples
===================

To read the field values, the monitor creates its own DataReader for each plotted topic while the chart
is open, so it joins the domain as a subscriber of that topic.

If the monitor cannot create that DataReader, the chart shows **Unable to read "<topic>"** with the
reason, and a **Retry** button that tries again.

.. toctree::
    :hidden:

    /rst/user_manual/pro/time_series
    /rst/user_manual/pro/event_charts
    /rst/user_manual/pro/xy_charts
