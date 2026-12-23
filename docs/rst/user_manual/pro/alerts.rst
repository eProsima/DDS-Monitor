.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _pro_alerts:

############
Alerts |Pro|
############

An alert watches the system for you and tells you when something is wrong: a value past a limit, a topic that goes
quiet, a high latency, a participant that leaves, or a problem that an application reports.

*DDS Monitor Pro* comes with :ref:`built-in alerts <pro_alerts_builtin>` for the most common problems, such as
incompatible QoS or lost samples. They are on from the start, and you can add your own.

.. thumbnail:: /rst/figures/screenshots/alerts_dashboard_pro.png
    :align: center

.. toctree::
    :hidden:

    /rst/user_manual/pro/alerts_panel
    /rst/user_manual/pro/alerts_dashboard

.. _pro_alerts_where:

Where to Find Them
==================

.. list-table::
    :header-rows: 1
    :widths: 45 55

    *   - To
        - Use
    *   - Create an alert, change it or turn it off
        - The :ref:`Alerts Panel <pro_alerts_panel>`, in the left sidebar.
    *   - See what the alerts raised, and act on it
        - The :ref:`Alerts Dashboard <pro_alerts_dashboard>`.
    *   - Know at a glance if something is wrong
        - The counters of the :ref:`status bar <pro_status_bar>`, one for each severity. Click one to open the
          dashboard.
    *   - See the problems of one entity
        - Right-click the entity and choose **View problems**.

.. _pro_alerts_lifecycle:

How an Alert Works
==================

An alert is raised once for each entity it watches, such as each DataWriter of a topic, or for each
:ref:`instance <pro_instance_view>` if you choose so. Each one is a row of the Alerts Dashboard, which counts how many
times it happened instead of adding a row every time.

A row goes through these states:

* **Firing**: the condition is met.
* **Acknowledged**: you marked it as seen. It keeps counting and no longer notifies.
* **Resolved**: the condition is over, or you resolved it. If the alert fires again soon after (5 minutes unless you
  change it), the same row opens again.

A muted alert keeps counting, but it does not run its script or show desktop notifications.

.. _pro_alerts_examples:

Examples
========

To follow any of them, open the |alert| **Alerts** panel and click |plus| **New alert**.
The editor opens in the lower part of the panel. It writes a name for the alert from its settings, which you can change
under **NAME**.
The :ref:`Alerts Panel <pro_alert_configuration_panel>` page describes every setting.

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
