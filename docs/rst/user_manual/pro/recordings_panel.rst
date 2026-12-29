.. include:: ../../exports/pro_alias.include
.. include:: ../../exports/roles.include

.. _pro_recording_configurations:
.. _pro_left_sidebar_recordings:

####################################
Recording Configurations Panel |Pro|
####################################

A recording configuration keeps every recording option under a name, so a recording made more than
once (each test run, every night) is started with one click.
Configurations also offer what the :ref:`Start Recording <pro_start_recording>` dialog does not: chosen topics or
whole domains, a single file for all domains, file size limits, the timestamp format and the safety margin.
See :ref:`pro_recording` for recording in general.

Open the panel with the |record| icon (tooltip *Recording Configurations*) in the left icon bar.
The icon is hidden in :ref:`offline mode <offline_mode>`.
The panel has a header (**RECORDINGS**, with |question| and |plus| **Add Recording Configuration**),
the **RECORDING CONFIGURATIONS** list, and the **Info** and **Configuration** tabs of the selected
configuration. Drag the divider between the list and the tabs to resize them.

.. figure:: /rst/figures/screenshots/recording_configurations_pro.png
    :align: center

The |question| button next to the **Configuration** tab opens a help on the configuration options.

Managing Configurations
=======================

* To create a configuration, click |plus| in the panel header, **New configuration** in an empty
  list, or **Create Configuration** in the **Start Recording** dialog.
  The new configuration is named *Recording* (*Recording 2*, *Recording 3*... if the name is
  taken), writes to your home folder and takes the defaults of eProsima DDS Recorder.
  Fill in the **Configuration** tab and click **Add Configuration**.
* Click a configuration in the list to see its settings in the **Info** tab and edit them in the
  **Configuration** tab. Click it again to deselect it.
* To change a configuration, edit it in the **Configuration** tab and click **Save Changes**.
  The tab confirms with *Configuration saved successfully.*, or says in red why the configuration
  cannot be saved.
* To copy a configuration, right-click it and select **Duplicate**. The copy is named
  *<name> (copy)*.
* To delete a configuration, right-click it, select **Delete**, and confirm with **Delete** in the
  **Delete Recording Configuration** dialog. This cannot be undone.

While a configuration is being recorded, it cannot be deleted, and saving changes to it shows *Stop
the recording before changing its configuration.*

The configurations are saved with the :ref:`workspace <workspace>`, and loading a workspace replaces
them with its own.

.. _pro_recording_configuration_options:

Configuration Options
=====================

The **Configuration** tab groups the options in sections. Sizes are in MB of 1,000,000 bytes.

**NAME**
    **Name** - the name in the list. It must be unique.

**OUTPUT**
    * **Folder** - where the files are written: a full path to an existing folder you can write to.
      Type it or choose it with **Browse...**.
    * **File name** - the name of the files, without extension (at most 100 characters).
    * **Timestamp format** - the ``strftime`` format of the timestamp that precedes the file name,
      computed when the recording starts. The default, ``%Y-%m-%d_%H-%M-%S_%Z``, makes names that
      sort by time.
    * **Use local time** - the timestamp in the machine's local time instead of UTC.
    * **Files** - an example of the names of the files a recording started now would write, or why
      the timestamp format is not valid.
    * **Safety margin (MB)** - the free disk space kept in the folder. The recording does not start
      with less, and stops when the free space falls below it. Minimum 10 MB, the default.
    * **Format** - **MCAP**, **SQLite**, or **MCAP and SQLite**.

**MCAP** (shown when MCAP is selected)
    * **Compression** - the algorithm and level, as in the :ref:`dialog <pro_start_recording>`.
    * **Force compression** - compresses every chunk, even when compression does not make it smaller.
      Otherwise such a chunk is written uncompressed.
    * **Log publish time** - each message's MCAP log time is the source timestamp set by the writer
      instead of the reception time, for tools that order the data by publication time.
    * **Max file size (MB)** with **Unlimited** (the default) - the size at which the recording stops.
      At least 0.003 MB.
    * **Size tolerance (MB)** - shown with a size limit: how much is written between checks of the
      real file size against its estimate. At least 1 MB.

**SQLITE** (shown when SQLite is selected)
    * **Data format** - **CDR and JSON**, **CDR** or **JSON**, as in the
      :ref:`dialog <pro_start_recording>`.
    * **Max file size (MB)** with **Unlimited** - at least 0.034 MB.
    * **Size tolerance (MB)** - at least 1 MB.

**TOPICS**
    What to record. See :ref:`pro_recording_topics`.

**ROS 2**
    **ROS 2 types (demangled topic and type names)** - as **ROS 2 types** in the
    :ref:`dialog <pro_start_recording>`.

.. _pro_recording_topics:

Choosing the Topics
===================

The **TOPICS** section offers three ways to choose what to record, and they combine:

**Record what is visualized** (on by default)
    Records the topics shown in Topic Spy, Topic Chart, Data Table or Image Display panes while
    recording, in every monitored domain, as **File → Start Recording...** does.

**Whole domains and topics to record**
    Lists each running monitor by its name: *Domain 0* for a domain monitor, *Discovery Server
    <locators>* for a Discovery Server monitor, and the profile name for a monitor started from an
    XML profile. Next to the name, a summary says what is selected (*whole domain*, *2 topics*,
    *no topics*), with *not monitored* added for a monitor of the configuration that is not running
    now. With no monitor running and none in the configuration, it reads *No domain is monitored.*

    * Turn on **Whole domain** to record every topic of that monitor, those discovered later
      included. DDS, ROS 2 and monitor internal topics (such as the Fast DDS statistics topics,
      ``rosout`` or ``parameter_events``) are not recorded.
    * Click the monitor's name to show its topics, filter them with **Filter topics...**, and check
      the topics to record. A chosen topic that is not discovered now is listed as
      *<topic> (not discovered)*, and is recorded once it is discovered.

**All domains in a single file**
    Records every domain in the same file, with one timeline. Topics with the same name in several
    domains are recorded as one topic.

A configuration that records nothing is refused with *Nothing to record: record what is visualized,
a whole domain or some topics.*
The files of a configuration describe only the topics it records.

.. _pro_recording_with_configuration:

Recording with a Configuration
==============================

Click the red circle at the right of a configuration in the list to start recording with it.
While it records, the configuration's name turns red with a **REC** label, and the button becomes
|stop|, which stops the recording.
The button is disabled while another recording is in progress, and when no monitor is running.

A recording starts only when a monitor of something it records is running. If it cannot start, the
**Info** tab of the configuration says why.

The **Info** tab shows the settings of the selected configuration. While the configuration is being
recorded, it also shows **RECORDING** with the samples, topics and time so far and the files being
written. After it stops, **LAST RECORDING** keeps the same figures, the samples lost, and the reason
the recording stopped by itself, if it did, until the monitor closes or a workspace is loaded.
