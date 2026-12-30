.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _bottom_panels:
.. _pro_bottom_panel:
.. _entity_summary_bar:
.. _pro_status_bar:

################
Status Bar |Pro|
################

The status bar, at the bottom of the *DDS Monitor Pro* window, shows what is being monitored, what the alerts
raised and how many entities there are, without opening any panel.

.. figure:: /rst/figures/screenshots/status_bar_pro.png
    :align: center

From left to right, it has:

* **What is being monitored**: *Not monitoring* (gray dot); *Monitoring · Domain 0* (green dot), which names up
  to two monitors, or *Monitoring · 3 monitors* when there are more; and *Recording playback* in
  :ref:`offline mode <offline_mode>`.
* **Alert counters**: the active alerts of each severity (critical, error, warning and information).
  Click a counter to open the :ref:`Alerts Dashboard <pro_alerts_dashboard>` with the alerts of that severity.
  When some alerts are muted, their number is shown next to the counters.
* **Entity counters**: the total number of entities discovered, across all the active monitors.

  * |participant| DomainParticipants.
  * |datawriter| DataWriters.
  * |datareader| DataReaders.
  * |topic| DDS Topics.

* **MCP chip**, at the right end, while the MCP server runs: the name assistants know this window by and the
  connected assistant. Click it to open the AI Assistants window (see :ref:`pro_mcp_chip`).

The entity counters update as entities are discovered or removed.
Hover over them to see a tooltip that names each one, under the heading *Entities discovered*.
When the **Show Proxy Entities** option is enabled in the **View** menu, a blue asterisk appears after the
counters to show that proxy entities are included in the totals, and the tooltip shows the proxy count of
each type in parentheses.
