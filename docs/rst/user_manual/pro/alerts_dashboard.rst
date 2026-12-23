.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _pro_alerts_dashboard:
.. _pro_alert_messages_panel:
.. _pro_problem_panel:
.. _pro_problem_summary:

######################
Alerts Dashboard |Pro|
######################

The *Alerts Dashboard* lists what the :ref:`alerts <pro_alerts_panel>` raised, with one row for each alert and
entity.
It also shows the problems of the DDS network, such as incompatible QoS, missed deadlines and lost samples,
because the :ref:`built-in alerts <pro_alerts_builtin>` raise each problem that the applications report.
See :ref:`pro_alerts_lifecycle` for the states of a row.

.. thumbnail:: /rst/figures/screenshots/alerts_dashboard_pro.png
    :align: center

.. _pro_alerts_dashboard_opening:

Opening the Alerts Dashboard
============================

Do one of the following:

* Use **Add → Alerts Dashboard** in the application menu bar, or the **Alerts Dashboard** card of a new tab.
* Click a severity counter in the :ref:`status bar <pro_status_bar>` to see the alerts of that severity.
* Right-click an entity and choose **View problems** to see its alerts only.
* Click **Show in Alerts Dashboard** in the :ref:`Alerts Panel <pro_alerts_panel>` to see what one alert
  raised.

.. _pro_alerts_dashboard_table:

The Table
=========

Each row has these columns:

* **Severity** and **State**: *Firing*, *Acknowledged* or *Resolved*.
* **Alert**: the name of the alert, marked *built-in* or *mine*.
* **Source** and **Topic**: the entity that raised it. With one alert per
  :ref:`instance <pro_instance_view>`, the source also shows the key of the instance.
* **Domain**, **Count** (how many times it happened) and **Last seen**.

Click a column title to sort by it, and drag its right edge to resize it.

To find a row:

* Click a severity counter in the title bar of the pane to see only that severity. Hold **Shift** to combine
  several.
* Choose the state (**Active**, **Acknowledged**, **Resolved** or **All states**) and the kind of alert (**All
  alerts**, **Built-in alerts** or **My alerts**).
* Type in the search box. It takes words and ``key:value`` filters, such as ``sev:warning``, ``sev:>=error``,
  ``state:firing``, ``topic:rt/odom``, ``host:robot-01``, ``alert:"Deadline missed"``, ``kind:reader`` or
  ``count:>100``.

The filters applied are listed under the search box. Click the cross of a filter to remove it.

The title bar also has a button that shows the occurrences per minute over the last 30 minutes, and
|file_up|, which exports the table to a CSV or JSON file.

.. _pro_alerts_dashboard_details:

Alert Details
=============

Click a row to open its details next to the table:

* How many times it happened, how long it has been firing and when it was first seen.
* **PROBLEM**: what the application reported. For incompatible QoS, it lists the endpoints that do not match and
  the QoS policies to blame, with a link to the compatibility rule of each policy.
  **Show in Architecture View** opens the :ref:`Architecture View <pro_architecture_view>` of the topic with
  the endpoint selected.
* **OCCURRENCES PER MINUTE**: a chart of the last 30 minutes.
* **ALERT**: **Show info** and **Edit alert** open the alert in the Alerts Panel.
* **LATEST OCCURRENCES**: click one to see its sample. **Show in a table** lists all of them in a
  :ref:`Data Table <pro_data_table>`, and **Plot on a chart** draws them on a chart.
* **HISTORY**: when the alert was raised, acknowledged and resolved.

The **ACTIONS** of the details are:

* **Acknowledge** stops the notifications of the row while it keeps counting. You can add a note.
* **Resolve** closes the row. For a data type conflict, it opens the conflict in a
  :ref:`Type Registration <register_type>` pane.
* **Mute** stops its notifications for 15 minutes, for 1 hour or until the monitor restarts.
* **Copy** copies the alert as text.

.. _pro_alerts_dashboard_config:

Right-Side Configuration Panel
==============================

The |gear| button opens the :ref:`right_pane_config` sidebar, which shows:

* **COLUMNS** - add, remove and reorder the columns. **Host** is available and not shown by default.
* **FILTERS** - show only the alerts of some entities. Choose a kind of entity, check the entities and add the
  filter. A participant's filter also takes its endpoints.
* **ALERTS** - choose which alerts the dashboard lists.
* **PANEL ACTIONS** - move, replace or split the pane.
