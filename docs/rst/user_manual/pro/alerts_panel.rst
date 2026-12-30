.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _pro_alerts:
.. _pro_alerts_panel:
.. _pro_alerts_panel_layout:

############
Alerts Panel
############

An alert says what to watch, when it fires and how serious that is.
The Alerts Panel, in the left sidebar, lists the alerts and is where you create, edit and turn them on or
off.
Each alert fires once for each entity it watches, and everything the alerts raise is listed in the
:ref:`Alerts Dashboard <pro_alerts_dashboard>` and counted in the :ref:`status bar <pro_status_bar>`.
See :ref:`pro_alerts_examples` for alerts to start from.

.. figure:: /rst/figures/screenshots/alert_panel_pro.png
    :align: center

The buttons in the title of the panel are |file_up| **Export Alerts**, |file_down| **Import Alerts**,
|question| **Help** and |plus| **New alert**.
Alerts are saved in the :ref:`workspace <workspace>`. Export them to a file to use them in another one.

.. note::

    When you load a workspace saved by an earlier version, its alerts are converted to the new ones.
    If a part of an alert cannot be restored, a dialog says which one and how to add it again.

.. _pro_alerts_list_panel:
.. _pro_alert_list_layout:

Alerts List
===========

The list has the alerts you create under **MY ALERTS**, and the ones that come with the monitor under
**BUILT-IN**.
Each row shows the severity of the alert, its name, the number of entities it is firing for, and a switch
that turns it on or off. Turning an alert off resolves what it has firing.

Select an alert to see how it is set up. The selected alert, and the one under the mouse, also show
|gear| **Configure** and |delete| **Delete**.

Right-click an alert for these actions:

* **Configure** opens it in the :ref:`editor <pro_alert_configuration_panel>`.
* **Show in Alerts Dashboard** lists what it raised.
* **Duplicate** makes a copy to edit.
* **Turn off** / **Turn on**.
* **Mute** stops its notifications for 15 minutes, for 1 hour or until the monitor restarts. The alert keeps
  counting. **Unmute** starts them again.
* **Reset to defaults** (built-in alerts) or **Delete** (your alerts).

.. _pro_alerts_builtin:

Built-in Alerts
---------------

The built-in alerts raise the problems that the applications report through the *Fast DDS* Monitor Service,
the participants that leave and the data type conflicts, with nothing to set up:

.. list-table::
    :header-rows: 1
    :widths: 25 20 55

    *   - Alert
        - Default severity
        - Fires when
    *   - **Incompatible QoS**
        - Error
        - A DataWriter and a DataReader of a topic do not match because of their QoS.
    *   - **Inconsistent topic**
        - Error
        - A topic with the same name has an inconsistent data type.
    *   - **Deadline missed**
        - Warning
        - An endpoint misses its deadline.
    *   - **Samples lost**
        - Warning
        - A DataReader loses samples.
    *   - **Liveliness lost**
        - Warning
        - A DataWriter does not assert its liveliness in time.
    *   - **Writer not alive**
        - Warning
        - A DataReader has matched DataWriters that are not alive.
    *   - **Participant left**
        - Information
        - A participant leaves the network.
    *   - **Data type conflict**
        - Warning
        - A domain sees a data type with a definition other than the one it uses. See
          :ref:`pro_type_conflicts`.

You can turn them off, change them and reset them to their defaults, but not delete them or change what they
watch.

.. _pro_alert_info_panel:
.. _pro_alert_data_layout:

Alert Info
==========

The **Info** tab, in the lower part of the panel, describes the alert selected in the list:

* Whether it is firing, how many times its condition happened and how many times it was raised in the
  session.
* **WHAT IT IS LOOKING AT**: the last value of each thing it watches, such as one row for each instance of a
  topic. The values show before the alert fires for the first time.
* **HOW IT IS SET UP**: its source, scope, condition, severity and notifications.

**Show in Alerts Dashboard** lists what the alert raised, and **Configure** opens the editor.

.. _pro_alert_configuration_panel:

Alert Configuration
===================

The **Configuration** tab is the alert editor. To open it for a new alert, do one of the following:

* Click |plus| **New alert** in the title of the panel.
* Use **Add → Alert** in the application menu bar.
* Right-click a field of a topic, a series in the legend of a chart, or a
  :ref:`custom series <custom_series_panel>`, and choose **Add alert…**. The editor opens with the source
  already filled in. The |alert| button in the title bar of a chart does the same for one of its series.

.. figure:: /rst/figures/screenshots/alert_configuration_pro.png
    :align: center

The editor has these sections. It only shows the fields that apply to the source and condition you choose.
Click **Add alert** at the end of the form to create the alert, or **Save** to keep the changes of an existing one.

.. _pro_alert_sources:

SOURCE
------

What the alert watches:

.. list-table::
    :header-rows: 1
    :widths: 28 72

    *   - Source
        - What it watches
    *   - Statistic
        - A statistic of the endpoints, such as the latency (in microseconds) or the throughput. Counters, such
          as the data count, are measured as a rate per second. The alert turns on the
          :ref:`statistics reader <statistics_readers_panel>` it needs.
    *   - Monitor Service status
        - A status that the applications report, such as deadlines missed or incompatible QoS.
    *   - Topic data member
        - The value of one field of a topic: past a threshold, equal to a value or one of several values, or
          any change.
    *   - Topic (samples)
        - The samples of a topic. It fires when no sample arrives for the number of seconds you set. Use it to
          know that a DataWriter stopped publishing.
    *   - Custom series
        - The value that a :ref:`custom series <custom_series_panel>` computes.
    *   - Entity discovery
        - A participant that is discovered or that leaves.
    *   - Data type conflicts
        - A data type that a domain sees with a definition other than the one it uses.

SCOPE
-----

* **Domains**, **Topic**, **Hosts** and **Users** narrow what the alert watches. Each one takes every entity by
  default, new ones included. Turn off its **All** switch to choose some.
  A topic that is not discovered yet can be added by its name.
* **Field**: for a topic data member, the field to watch.
* **One alert per**: how the alert is split into rows of the dashboard. On a topic with a key, choose
  **Instance key** to be warned about each :ref:`instance <pro_instance_view>` separately, such as each robot whose
  battery is low.

CONDITION
---------

* **Raise when** and **Is**: what is compared (the value, its absolute value or its change per second) and
  the threshold it must be above or below.
* **Clear when**: a second threshold that the value must go back past before the alert stops firing. It
  avoids an alert that starts and stops when the value moves around the threshold.
* **Hold for (s)**: how long the condition must last before the alert is raised.
* **Unit label**: the unit shown next to the values.

SEVERITY & LIFECYCLE
--------------------

* **Severity**: information, warning, error or critical.
* **Escalate after (s)**: raises the severity of an alert that keeps firing for that long.
* **Resolve after (s)**: how long the condition must be gone before the alert is resolved.
* **Reopen (s)**: a resolved alert that fires again within this time opens the same row again, instead of
  adding a new one.

NOTIFICATIONS
-------------

* **Script**: a program that runs on this computer when the alert is raised, when its severity rises and, at
  most every number of seconds you set, while it fires.
  Its only argument is the message of the alert, which is also in the variable ``DDS_MONITOR_MESSAGE``.
  On Windows it must be an ``.exe``, ``.com``, ``.bat`` or ``.cmd`` file, and the ``.bat`` and ``.cmd`` files
  get the message only in the variable.

  .. warning::

      The message holds names and values that come from the network. The script must treat it as text and never
      run it.

* **Desktop**: shows a notification of the operating system.
* **At most every (s)**: the shortest time between two notifications of the alert. Every occurrence is still
  counted.

NAME
----

The name of the alert in the list, in the dashboard and in the notifications. The editor writes one from the settings
until you type your own.

.. _pro_alerts_examples:

Examples
========

To follow any of them, open the |alert| **Alerts** panel and click |plus| **New alert**.
The editor opens in the lower part of the panel. It writes a name for the alert from its settings, which you can change
under **NAME**.
:ref:`pro_alert_configuration_panel` describes every setting.

.. _pro_alerts_example_quiet:

A Topic That Goes Quiet
-----------------------

This alert warns when a topic that should always have data stops receiving it.

#. Under **SOURCE**, set **Source** to **Topic (samples)**.
#. Under **SCOPE**, choose the topic.
#. Under **CONDITION**, **Raise when** is **No sample for**. Set **Seconds** to a time clearly longer than the period of
   the topic, such as :code:`5` for a topic with several samples per second.
#. Under **SEVERITY & LIFECYCLE**, set **Severity** to **Error**.
#. Click **Add alert**.

The alert fires when no sample arrives for 5 seconds, and it is resolved as soon as the samples come back.

.. note::

    It also fires when the monitor cannot read the topic, for example because its DataWriters announce another
    definition of the data type. See :ref:`pro_type_conflicts`.

.. _pro_alerts_example_value:

A Value out of Range, for Each Instance
---------------------------------------

This alert warns when the battery of a robot is low. The topic has a key, the identifier of the robot, so each robot
gets its own row.

#. Under **SOURCE**, set **Source** to **Topic data member**.
#. Under **SCOPE**, choose the topic and then the field, such as ``battery_level``.
#. In **One alert per**, choose **Instance key**.
#. Under **CONDITION**, set **Raise when** to **Value**, and **Is** to *below* :code:`50`.
#. Turn on **Clear when** and set it to :code:`60`.
#. Click **Add alert**.

The alert fires for a robot when its battery goes below 50, and it is resolved some seconds after the battery goes over
60. Without **Clear when**, a battery that moves around 50 would raise and resolve the alert again and again.

.. _pro_alerts_example_latency:

A Latency over a Limit
----------------------

This alert warns when the latency of a topic stays high, and ignores short peaks.
The applications must publish the *Fast DDS* statistics.

#. Under **SOURCE**, set **Source** to **Statistic** and **Statistic** to **Latency**.
#. Under **SCOPE**, turn off **All topics**, click **None** and check the topic.
   Keep **All topics** on to watch all of them.
#. Under **CONDITION**, set **Raise when** to **Value**, and **Is** to *above* :code:`5000`. The latency is in
   microseconds, so this is 5 milliseconds.
#. Set **Hold for (s)** to :code:`10`, so the latency must be high for 10 seconds before the alert is raised.
#. Click **Add alert**.

The alert turns on the :ref:`statistics reader <statistics_readers_panel>` of the latency by itself.
It adds a row for each DataWriter whose latency is over the limit.

.. _pro_alerts_offline:

Alerts in a Recording
=====================

While a :ref:`recording is open <offline_mode>`, the alerts on topic data, topics, custom series and data
type conflicts are evaluated over the range loaded. What they raise is listed in the Alerts Dashboard and
marked on the playback bar.
A recording has no statistics, no Monitor Service statuses and no discovery events, so the alerts on those are
listed dimmed and cannot be selected.
