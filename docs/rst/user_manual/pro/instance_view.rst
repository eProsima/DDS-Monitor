.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _pro_instance_view:

###################
Instance View |Pro|
###################

A topic with a key carries the data of several *instances*, one for each value of the key: one for each robot,
sensor or, in *Shapes Demo*, one for each color.
The *Instance View* lists the instances of a topic and their state, and opens each one in the other views.

.. thumbnail:: /rst/figures/screenshots/instances_view_pro.png
    :align: center

A topic whose data type has no key has no instances to list.

.. note::

    The view reads the topic while it is open, and it lists the instances whose samples it receives.
    An instance that was written before you opened the view, and not again since, is not listed.

.. _pro_instance_view_opening:

Opening an Instance View
========================

Do one of the following:

* Right-click a topic and choose **Open Instance View**.
* Select a topic in the :ref:`Topics Panel <topics_panel>` and click |key| in the title of its
  :ref:`instances <topics_panel_instances>`.
* Use **Add → Instance View** in the application menu bar, or the **Instance View** card of a new tab. Then choose
  the monitor and the topic in the configuration panel and click **Open topic**.
* Click the |three_dots_menu| button in the title bar of any pane, then choose
  **Split right**, **Split down** or **Replace panel**, and **Instance View**.

.. _pro_instance_view_table:

The Table
=========

The table has a row for each instance, with a column for each member of the key, the hash of the key and its
state:

* **Alive**: a DataWriter writes the instance.
* **Disposed**: a DataWriter disposed the instance.
* **No writers**: no DataWriter writes the instance.

To find an instance, type in the search box. **Search in** limits the search to one member of the key.
The selector on the right lists only the instances in one state.
Click a column title to sort by it.

To write the instances shown to a file, use **ACTIONS → Export to CSV** in the
:ref:`configuration panel <pro_instance_view_configuration_panel>`.

.. _pro_instance_view_actions:

Instance Details and Actions
============================

Select an instance to see its key, its hash and its state next to the table.
The buttons under **ACTIONS** are also in the menu that opens when you right-click an instance:

* **Open Data Table** lists its samples in a :ref:`Data Table <pro_data_table>`.
* **Show domain view** opens the :ref:`Domain View <pro_domain_view>` with the instance shown under its topic.
* **Show architecture view** opens the DataWriter of the instance in the
  :ref:`Architecture View <pro_architecture_view>`.
* **Spy this instance** opens a :ref:`Topic Spy <dockable_spy_pane>` that shows the samples of this instance only.
* **Chart this instance** opens a :ref:`Topic Chart <topic_charts>` and asks which field of the instance to plot.
* **Data type IDL view** opens the :ref:`IDL <dockable_idl_pane>` of the data type of the topic.
* **Copy key** and **Copy hash** copy them to the clipboard.

You can also drag an instance onto a Time Series or an Event Chart of the same domain, and choose the field to
plot.

.. _pro_instance_view_config:
.. _pro_instance_view_configuration_panel:

Right-Side Configuration Panel
==============================

The |gear| button opens the :ref:`right_pane_config` sidebar, which shows:

* **MONITOR** and **TOPIC** - choose another topic and click **Apply & Reset Topic** to list its instances.
* **INSTANCE LABEL** - how an instance is named: with its **Full key**, with its **Hash only**, or with **One key
  field**.
* **TABLE COLUMNS** - show, hide and reorder the columns. **Samples** and **Last update** are hidden by default.
* **ACTIONS** - **Show All Columns**, **Hide All Columns**, and **Export to CSV** to write the instances shown to a
  file.
* **PANEL ACTIONS** - move, split or replace the pane.

See :ref:`Configuration by Pane Type <pro_right_pane_config_instances>` for a screenshot of the panel.

.. _pro_instances_elsewhere:

Instances in Other Views
========================

.. list-table::
    :header-rows: 1
    :widths: 30 70

    *   - View
        - What you can do
    *   - :ref:`Topics Panel <topics_panel_instances>`
        - List the instances of the selected topic.
    *   - :ref:`Topic Charts <topic_charts>`
        - Plot a field of one instance. The legend shows its key, such as ``Square / x [color=BLUE]``.
    *   - :ref:`XY Chart <xy_charts>`
        - Choose an instance for each axis.
    *   - :ref:`Topic Spy <dockable_spy_pane>`
        - Show the samples of the instances you choose.
    *   - :ref:`Data Table <pro_data_table>`
        - List the samples of one instance.
    *   - :ref:`Domain View <pro_domain_view_instances>`
        - Show the instances under a topic, with a line to the DataWriter that wrote each one last.
    *   - :ref:`Alerts <pro_alerts_panel>`
        - Raise an alert for each instance.

.. _pro_instance_view_offline:

Instances in a Recording
========================

While a :ref:`recording is open <offline_mode>`, the view lists the instances with samples in the range loaded.
A recording does not hold the state of the instances, so the table shows the samples and the last update of each
one instead.
