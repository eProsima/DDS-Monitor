.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _register_type:

#######################
Type Registration |Pro|
#######################

The *Type Registration* pane lets you register a user-supplied data type from its IDL definition so it can
be used across the monitor even for topics whose type was never discovered on the network (for
example, *Safe DDS* topics). Once a type is registered, it can be paired with any topic name when
:ref:`spying <dockable_spy_pane>`, :ref:`publishing <publisher_pane>`, or :ref:`charting
<topic_charts>`, on the domains it is registered for.
The :ref:`Data Types Panel <pro_data_types_panel>` lists the types of each domain, and :ref:`pro_data_types` explains
when you need to register one.

Where the :ref:`Topic Type (IDL) <dockable_idl_pane>` pane only *displays* the IDL of an
already-discovered topic, the Type Registration pane *supplies* a type definition to the monitor.

.. thumbnail:: /rst/figures/screenshots/register_type_pro.png
    :align: center

.. _register_type_opening:

Opening a Type Registration Pane
================================

To open a new Type Registration pane, do one of the following:

* Use **Add → Type Registration** in the application menu bar.
* Click |plus| **Register a type** in the :ref:`Data Types Panel <pro_data_types_panel>`, or select a type there and
  click **Register another definition**.
* Click the three-dots button in the header of any existing pane, choose **Split right** or
  **Split down**, and select **Type Registration** to open a new pane alongside the current one, or
  choose **Replace panel** to replace the current pane with a Type Registration pane.

.. _register_type_workflow:

Registering a Type
==================

The pane has the following steps, from top to bottom.

**IDL SOURCE**
    Where the definition comes from:

    * **Single IDL**: one type, from an IDL that you upload, write or paste. The rest of the steps below are for it.
    * **IDL directory**: every structure in a directory of IDL files (see :ref:`register_type_directory`).
    * **Data type conflicts**: the types with more than one definition (see :ref:`pro_type_conflicts`).

**SELECT AN EXISTING TYPE OR START FROM SCRATCH**
    A dropdown listing every already-known type plus a **Start from scratch** entry.

    * Choosing **Start from scratch** clears the editor so you can write or paste a fresh IDL.
    * Choosing an existing type loads its IDL into the editor as a starting point; edit it and give it
      a new name to register a new type.

**IDL STRUCT**
    A dropdown listing every struct parsed from the IDL, shown with its fully-qualified name
    (modules included, e.g. ``a::b::MyType``). It defaults to the last struct found in the IDL. When
    the IDL contains no struct the dropdown shows *No struct found in the IDL*.

**REGISTER AS**
    A text field with the name under which the type will be registered. It defaults to the selected
    struct's name.

    If you change it to a name that is **not** a struct in the IDL, the type is registered under that
    name as an *XTypes alias* of the selected struct, and the struct itself is left unchanged. Use this
    to register a type under the exact name a topic expects. The name must not match a different
    struct in the IDL. It is a type name, not a topic name.

**REGISTER FOR**
    The domains that use the definition: **All domains, and the ones monitored later**, or the ones you check. The
    same name can have a different definition on each domain.

**IDL**
    The IDL editor. Use **Upload IDL** to load an ``.idl`` file, or write or paste the IDL directly.
    The pane links to the `Fast DDS Gen data types documentation
    <https://fast-dds.docs.eprosima.com/en/latest/fastddsgen/dataTypes/dataTypes.html>`__ as a
    reference for the accepted syntax.

    If the main IDL contains ``#include`` directives, a tab appears for each included file: the
    first tab is the main file and the remaining tabs are the includes. Fill in the contents of each
    included file. Tabs that are still empty are marked with a red dot. Uploading an ``.idl`` file
    automatically pre-fills sibling ``.idl`` files found next to it.

**Save**
    Registers the type. The button is enabled only when both the *REGISTER AS* name and the IDL are
    non-empty. A status line above the button reports the result in green on success or red on error.

.. _register_type_results:

Registration Results
====================

* On success the pane reports the domains the type was registered for, such as *Type '<name>' registered for all
  domains, and the ones monitored later.*
* When the type completes a topic that had been discovered without type information, the pane reports
  that the previously incomplete type now has its definition.
* Validation errors (for example, malformed IDL) are shown verbatim in red.

The registered type can be paired with any topic name on the domains it is registered for.
Registered type definitions are preserved when you :ref:`save and restore a workspace <workspace>`.
To remove one, use **Unregister** in the :ref:`Data Types Panel <pro_data_types_panel>`.

.. _register_type_directory:

Registering a Directory of IDL Files
====================================

Choose **IDL directory** under **IDL SOURCE** and click **Choose directory**.
The pane lists every ``.idl`` file in the directory and in the directories inside it. The files can include each other.
Select a file to read or edit it; the edits stay in the monitor and do not change the file on disk.

.. thumbnail:: /rst/figures/screenshots/idl_directory_pro.png
    :align: center

Choose the domains under **REGISTER FOR** and click **Load all IDLs** to register every structure that the files
declare. **RESULTS** then lists each type and whether it was registered.
**Reload** reads the directory again, and **Change** chooses another one.

.. _pro_type_conflicts:

Data Type Conflicts
===================

A *data type conflict* happens when a domain sees a type with a definition other than the one it uses, for example
because two applications were built with different versions of the same IDL.
The monitor uses one of the definitions, and it can read the topics that use the other only if *Fast DDS* finds both
compatible. Otherwise their panes, charts and alerts receive no samples until you choose a definition.
The :ref:`built-in alert <pro_alerts_builtin>` **Data type conflict** warns about it, and the
:ref:`Data Types Panel <pro_data_types_panel>` marks the type.

Choose **Data type conflicts** under **IDL SOURCE** to list them. Select a conflict to compare the definitions: the
lines marked with a minus sign are only in the one in use, and the lines marked with a plus sign are only in the other.

.. thumbnail:: /rst/figures/screenshots/type_conflicts_pro.png
    :align: center

Then do one of the following:

* Click **Use discovered** (**Use recorded** in a recording) to register the other definition for the domains in
  **REGISTER FOR**. The monitor asks you to confirm it and lists the panes and alerts that start again with the new
  definition.
* Click **Edit** to open the other definition in the **Single IDL** editor and change it before registering it.
* Click **Keep current** to keep the definition in use.

After **Use discovered** or **Keep current**, the conflict is no longer listed and its alert is resolved.

.. _register_type_offline:

Availability in Offline Mode
============================

You can register types in :ref:`offline mode <offline_mode>`. A type registered
for a recording decodes the recorded topics whose type was not known.

.. _register_type_config:

Right-Side Configuration Panel
==============================

Opening the :ref:`right_pane_config` sidebar for a Type Registration pane (via the |gear| button) shows a
*TYPE REGISTRATION* panel. All editing happens inside the pane itself, so the sidebar only has the
shared **PANEL ACTIONS** (move, replace and split). See :ref:`right_pane_config` for the full
configuration panel reference.
