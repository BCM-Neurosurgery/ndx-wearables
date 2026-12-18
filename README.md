# ndx-wearables Extension for NWB

Store data from wearable devices in NWB

This extension is designed to help store data collected from a wide variety of wearable devices in a cross-device 
capable way, and with an eye towards clinical applications.
For more details about the extension, see the paper "NDX-Wearables: An NWB Extension for Clinical Neuroscience" 
([TechRxiv preprint](https://www.techrxiv.org/doi/full/10.36227/techrxiv.176300521.13882690/v1)).


## Installation

Create a new Python environment. Python 3.10 or newer is required (pynwb 4.2); Python 3.10-3.12 are tested in CI.

```terminal
conda create -n <env_name> python=3.11
```
You should be able to install from pypi using `pip install ndx-wearables`

If you would like to install and contribute to developing the package, follow the instructions below 
in [Installing in editable mode](#Installing-in-editable-mode)

## Usage

To see how the data stored using this extension looks, visit our example dataset on the
[EMBER Archive](https://dandi.emberarchive.org/dandiset/000207).

You can also generate a local copy of a synthetic datasets by running the relevant `examples/` scripts, for instance
```
python examples/activity_classification.py
```


## Notes on Extension Usage

This extension provides three key classes (`WearableTimeSeries`, `WearableEnumSeries`, `WearableEvents`) to cover:
- `WearableTimeSeries` for general time series data sampled from a wearable device, such as blood oxygenation level
- `WearableEnumSeries` for categorical variables over time with pre-defined meanings (for example sleep stages over time)
- `WearableEvents` for sparse events over long time periods (e.g. exercise events)

In addition to these classes, metadata may be required, including:
- `wearable_device` is required for classes that link to a device (a `WearableDevice`)
- `algorithm` is required for many classes to indicate how the data was derived 

The `PhysiologicalMeasure` class is provided to group together similar physiological measurements (e.g. heart rate variability, motion) from different devices/sources. This could include redundant measurements of the same physiological variable, or multiple measurements which will be fused by later processing to estimate an unknown quantity (e.g. multiple accelerometer measurements).

If these arguments are omitted, instantiating the class will raise an error. You can find working examples in the scripts under `examples`.

### Devices

The device manufacturer is stored on a `DeviceModel` (pynwb 4.2 deprecates `Device.manufacturer`).
The model must also be added to the file, which `create_device_model` does:

```python
model = nwbfile.create_device_model(name="ExampleCo wearable", manufacturer="ExampleCo")
device = WearableDevice(name="wearable_device", description="Example wearable", location="wrist", model=model)
nwbfile.add_device(device)
```

### Events

`WearableEvents` extends the core NWB `EventsTable` (one row per event), so it inherits its features:
`source_description` (where the events came from), the optional `duration` (seconds; `NaN` if unknown) and
`annotation` (free text) columns, and the `add_event` method:

```python
events = WearableEvents(
    name="workouts", description="Workouts detected by the watch", source_description="Device-detected workouts",
    wearable_device=device, algorithm="vendor_v1",
    columns=[VectorData(name="workout_type", description="Type of workout")],
)
events.add_event(timestamp=10.0, duration=1800.0, annotation="morning run", workout_type="run")
events.add_event(timestamp=7200.0, duration=float("nan"), annotation="length unknown", workout_type="walk")
```

## Arguments for ndx-wearables Classes

| Class Name             | Required Arguments                                                     | Optional Arguments                            |
|------------------------|------------------------------------------------------------------------|-----------------------------------------------|
| `WearableDevice`       | `name`, `location`                                                     | `description`, `model`, `serial_number`, `os_software_version` |
| `WearableTimeSeries`   | `name`, `data`, `unit`, `wearable_device`, `algorithm`, and `timestamps` or `rate` | `description`, `comments`, `starting_time`, `resolution`, `conversion`, `offset`, `continuity` |
| `WearableEnumSeries`   | `name`, `data`, `wearable_device`, `algorithm`, `meanings`, and `timestamps` or `rate` | `description`, `comments`, `starting_time`, `resolution`, `conversion`, `offset`, `continuity` |
| `WearableEvents`       | `name`, `description`, `wearable_device`, `algorithm`                  | `columns`, `meanings_tables`, `source_description` |
| `PhysiologicalMeasure` | `name`                                                                 | `wearable_time_series`, `wearable_enum_series`, `wearable_events` |

### Data requirements

- `WearableTimeSeries.data`: 2-D array (time × values). Any dtype.
- `WearableEnumSeries.data`: 1-D array with one category label per timestamp. Any dtype (e.g. strings or integer
  codes). `unit` is set to `"category"` automatically.
- `WearableEnumSeries.meanings`: a `DynamicTable` describing each label. The constructor accepts `None`, but the
  file then fails validation. The table must also be added to the file, e.g. to the same processing module
  (see `ndx_wearables.categorical_enums` for pre-built tables).
- `WearableEvents`: one row per event, added with `add_event(timestamp=..., ...)` (or `add_row`). `timestamp` is
  required (seconds from session start). If the optional `duration` or `annotation` column, or a custom column, is
  used, every row needs a value. Values in a column can be documented with `meanings_tables=`.
- `PhysiologicalMeasure`: add series/events with `add_wearable_time_series`, `add_wearable_enum_series` and
  `add_wearable_events`.
- `WearableDevice`: `manufacturer`, `model_number` and `model_name` are still accepted but deprecated in pynwb;
  use `model` instead.


These reflect typical usage in constructors. For full context or updates, refer to the class definitions in
[`src/pynwb/ndx_wearables`](src/pynwb/ndx_wearables) and usage examples in [`examples`](examples).


## Developing the extension

We use a gitflow model for collaborative development. Each feature should be created on a branch that branches off of 
the `develop` branch. Draft PRs back into develop should be open for each WIP feature, and marked as ready for review 
once the feature is complete. Periodic releases will be made from develop into `main`.

### Installing in editable mode
Navigate to the project root `cd path/to/ndx-wearables`, then install the required dependencies. For developers, use:

```terminal
pip install -r requirements-dev.txt
```
or, to install the package together with its unpinned development dependencies:
```terminal
pip install -e ".[dev]"
```
Custom extensions are added to the extension spec YAML file by running:

```terminal
python src/spec/create_extension_spec.py
```

After running this script, you can verify that the extensions are correctly added to `spec/ndx-wearables.extensions.yaml`.

Running test code may be done with PyTest using the test files located in `src/pynwb/tests`.

To use custom extensions outside a PyTest setting, they must be registered by navigating to the directory root and installing the package:
```terminal
cd path/to/ndx-wearables
pip install -e .
```

---
This extension was created using [ndx-template](https://github.com/nwb-extensions/ndx-template).
