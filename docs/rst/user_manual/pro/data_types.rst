.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _pro_data_types:

################
Data Types |Pro|
################

To show the samples of a topic, the monitor needs the definition of its data type: the fields it has and their types.
Most of the time there is nothing to do, because the applications announce it.
This section explains what to do when they do not, or when they do not agree.

.. thumbnail:: /rst/figures/screenshots/register_type_pro.png
    :align: center

.. toctree::
    :hidden:

    /rst/user_manual/pro/data_types_panel
    /rst/user_manual/pro/idl_view
    /rst/user_manual/pro/register_type

.. _pro_data_types_where:

Where to Find Them
==================

.. list-table::
    :header-rows: 1
    :widths: 45 55

    *   - To
        - Use
    *   - See every data type, its definition and the topics that use it
        - The :ref:`Data Types Panel <pro_data_types_panel>`, in the left sidebar.
    *   - Read or copy the definition of the type of one topic
        - A :ref:`Topic Type (IDL) <dockable_idl_pane>` pane.
    *   - Give the monitor a definition, or a directory of them
        - A :ref:`Type Registration <register_type>` pane.
    *   - Choose between two definitions of the same type
        - The :ref:`data type conflicts <pro_type_conflicts>` of a Type Registration pane.

.. _pro_data_types_origin:

How the Monitor Learns a Type
=============================

* **From the applications.** An application that uses *Fast DDS* announces the definition of its types by default, and
  the monitor shows them as *Discovered*.
* **From you.** You register a type from its IDL, and the monitor shows it as *Registered*. A registered definition
  stays when an application announces another one. The :ref:`workspace <workspace>` saves it.

Each monitored domain has its own types: the same name can have a different definition on each domain.

.. _pro_data_types_missing:

When a Definition Is Missing
============================

Some applications announce only the name of the type. This happens with *Safe DDS*, and with *Fast DDS* applications
that turn off the propagation of types or whose code was generated without type information.

The :ref:`Data Types Panel <pro_data_types_panel>` lists the type as *Name only*. The monitor sees its topics and their
endpoints, but it cannot spy, chart or publish their data.

To fix it, get the IDL of the type and :ref:`register it <register_type_workflow>` with the same name that the
applications use. The panes that were waiting for the type start by themselves.

.. _pro_data_types_disagree:

When Two Definitions Disagree
=============================

If two applications were built with different versions of an IDL, the domain has two definitions of one type.
The monitor uses one of them, and it may not be able to read the topics that use the other.

The built-in alert **Data type conflict** warns about it. See :ref:`pro_type_conflicts` to compare the definitions and
choose one.
