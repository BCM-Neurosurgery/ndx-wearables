Overview
========

ndx-wearables stores data collected from a wide variety of wearable devices in NWB, in a cross-device capable way
and with an eye towards clinical applications. For more details, see the paper "NDX-Wearables: An NWB Extension for
Clinical Neuroscience" (`TechRxiv preprint <https://www.techrxiv.org/doi/full/10.36227/techrxiv.176300521.13882690/v1>`_).

Requires Python 3.10 or newer and pynwb 4.2 or newer. Install with ``pip install ndx-wearables``.

Data types
----------

- ``WearableDevice``: the wearable device that recorded the data (extends ``Device``, adds ``location``).
- ``WearableTimeSeries``: general time series data sampled from a wearable device, such as blood oxygenation level.
- ``WearableEnumSeries``: categorical variables over time with pre-defined meanings, such as sleep stages.
- ``WearableEvents``: sparse events over long time periods, such as exercise events (extends the core
  ``EventsTable``).
- ``PhysiologicalMeasure``: groups similar physiological measurements (e.g. heart rate variability, motion) from
  different devices/sources. This could include redundant measurements of the same physiological variable, or
  multiple measurements which will be fused by later processing to estimate an unknown quantity.

The series and events types require ``wearable_device`` (a link to a ``WearableDevice``) and ``algorithm`` (how the
data was derived from raw sensor readings).

Devices
-------

The device manufacturer is stored on a ``DeviceModel`` (pynwb 4.2 deprecates ``Device.manufacturer``). The model
must also be added to the file, which ``create_device_model`` does:

.. code-block:: python

    model = nwbfile.create_device_model(name="ExampleCo wearable", manufacturer="ExampleCo")
    device = WearableDevice(name="wearable_device", description="Example wearable", location="wrist", model=model)
    nwbfile.add_device(device)

Events
------

``WearableEvents`` extends the core NWB ``EventsTable`` (one row per event), so it inherits its features:
``source_description`` (where the events came from), the optional ``duration`` (seconds; ``NaN`` if unknown) and
``annotation`` (free text) columns, and the ``add_event`` method:

.. code-block:: python

    events = WearableEvents(
        name="workouts", description="Workouts detected by the watch", source_description="Device-detected workouts",
        wearable_device=device, algorithm="vendor_v1",
        columns=[VectorData(name="workout_type", description="Type of workout")],
    )
    events.add_event(timestamp=10.0, duration=1800.0, annotation="morning run", workout_type="run")
    events.add_event(timestamp=7200.0, duration=float("nan"), annotation="length unknown", workout_type="walk")

Constructor arguments
---------------------

.. list-table::
    :header-rows: 1
    :widths: 20 40 40

    * - Class
      - Required arguments
      - Optional arguments
    * - ``WearableDevice``
      - ``name``, ``location``
      - ``description``, ``model``, ``serial_number``, ``os_software_version``
    * - ``WearableTimeSeries``
      - ``name``, ``data``, ``unit``, ``wearable_device``, ``algorithm``, and ``timestamps`` or ``rate``
      - ``description``, ``comments``, ``starting_time``, ``resolution``, ``conversion``, ``offset``,
        ``continuity``
    * - ``WearableEnumSeries``
      - ``name``, ``data``, ``wearable_device``, ``algorithm``, ``meanings``, and ``timestamps`` or ``rate``
      - ``description``, ``comments``, ``starting_time``, ``resolution``, ``conversion``, ``offset``,
        ``continuity``
    * - ``WearableEvents``
      - ``name``, ``description``, ``wearable_device``, ``algorithm``
      - ``columns``, ``meanings_tables``, ``source_description``
    * - ``PhysiologicalMeasure``
      - ``name``
      - ``wearable_time_series``, ``wearable_enum_series``, ``wearable_events``

Data requirements
-----------------

- ``WearableTimeSeries.data``: 2-D array (time x values). Any dtype.
- ``WearableEnumSeries.data``: 1-D array with one category label per timestamp. Any dtype (e.g. strings or integer
  codes). ``unit`` is set to ``"category"`` automatically.
- ``WearableEnumSeries.meanings``: a ``DynamicTable`` describing each label. The constructor accepts ``None``, but the
  file then fails validation. The table must also be added to the file, e.g. to the same processing module (see
  ``ndx_wearables.categorical_enums`` for pre-built tables).
- ``WearableEvents``: one row per event, added with ``add_event(timestamp=..., ...)`` (or ``add_row``). ``timestamp``
  is required (seconds from session start). If the optional ``duration`` or ``annotation`` column, or a custom
  column, is used, every row needs a value. Values in a column can be documented with ``meanings_tables=``.
- ``PhysiologicalMeasure``: add series/events with ``add_wearable_time_series``, ``add_wearable_enum_series`` and
  ``add_wearable_events``.
- ``WearableDevice``: ``manufacturer``, ``model_number`` and ``model_name`` are still accepted but deprecated in
  pynwb; use ``model`` instead.

Working examples are in the ``examples`` folder of the
`repository <https://github.com/BCM-Neurosurgery/ndx-wearables>`_.
