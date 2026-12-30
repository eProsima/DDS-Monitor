.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _pro_data_types_panel:

######################
Data Types Panel |Pro|
######################

The *Data Types Panel* is a left sidebar panel that lists every data type the monitor knows, for each domain
that is monitored. Use it to read the definition of a type, to see which topics use it, and to register or
remove a definition.
See :ref:`pro_data_types` for how the monitor learns the types.

.. figure:: /rst/figures/screenshots/data_types_panel_pro.png
    :align: center

Open it with the |types| icon of the icon bar, or right-click a topic and choose **Show in Data Types**.

.. _pro_data_types_list:

Types List
==========

The list shows the types by name, each with its domain in brackets. A type that several domains know has a row for
each one. With several monitors, a selector under the filter shows the types of one domain only.
Type in the filter to find a type by its name.

Each type is in one of these states:

* **Registered**: you registered its definition in this monitor. The definition stays when the network
  announces another one.
* **Discovered**: the applications announced its definition.
* **Name only**: the applications announce the name of the type and not its definition, so the monitor cannot
  read the data of its topics. Register its definition to read them.
* **Unregistered**: you removed its definition from the domain. Its topics wait for another one.

A mark next to a type warns that the domain has seen :ref:`conflicting definitions <pro_type_conflicts>` of it.

Right-click a type to copy its name, to register a definition, to publish on a new topic of that type, or to
remove it from its domain or from all the domains.
Click |plus| **Register a type** in the title of the panel to open an empty
:ref:`Type Registration <register_type>` pane. While the panel has no types, the empty list shows a
**Register a type** button that does the same.

.. _pro_data_types_details:

Type Details
============

Select a type to see its details in the **TYPE DEFINITION** section, under the list:

* **Register another definition** (**Register a definition** for a type known only by its name) opens a
  :ref:`Type Registration <register_type>` pane with its IDL.
* **Unregister** removes the definition from the domain of the row, or from all the domains.
* **DEFINITION**: where the definition comes from and, for a registered one, the domains it is registered for.
* **TOPICS**: the topics that use the type. The buttons of a topic open it in a
  :ref:`Topic Spy <dockable_spy_pane>` and open its :ref:`context menu <topics_panel_context_actions>`,
  where **Open Topic Chart** asks which field to plot.
* **IDL**: the definition, with |copy| to copy it.

In :ref:`offline mode <offline_mode>`, the panel lists the types of the recording.
