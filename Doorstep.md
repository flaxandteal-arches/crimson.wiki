## Updating Modules

Arches doorstep works with modules. These modules are run as a process to check and analyze the data and return any errors. By splitting the functionality into different modules, we can import various dependencies and run only the checks needed for a particular step.

The modules are stored in the `arches_doorstep` repository in the `inbuilt_processors` directory.

### Adding a New Module

To add a new module, follow these steps:

1. **Create the Module**: Add your module in the `inbuilt_processors` directory.

2. **Register the Module**:

   - Open `arches_doorstep/apps.py`.
   - Add `arches_doorstep.inbuilt_processors.your_processor` to the inbuilt processors list.

3. **Configure the Module**:

   - Open `crimson/settings.py`.
   - Locate the `ARCHES_DOORSTEP_INI` configuration and add your processor to the list:
     ```python
     ARCHES_DOORSTEP_INI = {
         "definitions": {
             "my_processor": {
                 "module": "arches_doorstep.inbuilt_processors.your_processor",
                 "configuration": {"include": ["mapping"]}
             }
         }
     }
     ```
     The configuration allows you to pass initial data (e.g., the `mapping` string) to the module.

4. **Add Dependencies** (if applicable):

   - Open `pyproject.toml` in both the `crimson` and `arches_doorstep` directories.
   - Add the new dependencies to the `dependencies` list:
     ```toml
     dependencies = [
         'ltldoorstep @ git+https://github.com/flaxandteal/doorstep#development',
         'shapely',
         'geojson_utils',
         'geopandas',
         'scipy',
         'arches>=7.6.0,<7.7.0',
         'fuzzywuzzy>=0.18.0',
         'rapidfuzz>=3.11.0',
     ]
     ```

5. **Rebuild Containers**: Run the following command to rebuild the project:

   ```bash
   make docker-compose CMD="build"
   ```

## Accessing the Module

To run the modules, adapt the functions within `import_single_csv_with_processing.py`. This script acts as the backend for the ETL module.

#### `data_info`

**Description**: Processes a CSV file and returns a validation and processing report. It determines whether to run processing in-process or via a server based on the `ARCHES_DOORSTEP_SERVER` setting (currently, only in-process is implemented).

**Parameters:**

- `csv_file` (bytes): The CSV file content.
- `modules` (list[str], optional): List of processor names to use. If `None`, all processors are used.
- `data` (dict, optional): Additional data to pass to the processors (e.g., mapping information).

**Returns:**

- `dict`: The serialized report from all processors.

**Example Usage:**

```python
report = self.data_info(csv_file, modules=['processor1', 'processor2'], data={'mapping': mapping_data})
```

#### `_data_info_in_process`

**Description**: Processes a CSV file using processors defined in `ARCHES_DOORSTEP_INI`. It uses the Dask engine, combines reports, and returns the serialized result.

**Parameters:**

- `csv_file` (bytes): The CSV file content.
- `only` (list[str], optional): List of processor names to use. Defaults to all.
- `data` (dict, optional): Additional data to pass to the processors.

**Returns:**

- `dict`: The serialized report from all processors.

**Example Usage:**

```python
report = self._data_info_in_process(csv_file, only=['processor1', 'processor2'], data={'mapping': mapping_data})
```

## Passing Data to Modules

You can pass additional data to modules via `data_info`. For example, `_data_info_in_process` includes:

```python
if "mapping" in context.configuration.get("include", []):
    context.settings["mapping"] = data
```

In the module, access this data using:

```python
mapping = json.loads(context.settings['mapping'])
```

An example can be found in `concept_checker.py`.