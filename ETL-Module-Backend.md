# Documentation: ETL Module Methods

The main backend functionality in terms of calling arches functionality is done through the:
`import_single_csv_with_processing.py`

This script contains several functions for getting data from arches as well as running doorstep modules.

`read` - this is called when the csv file is initially uploaded and added. This will save the csv to the default storage

`process` - this runs after the nodes have been selected and generate the errors

`update_csv_data` - this updates the concept, resource and dates to the correct format. It reads the original csv, replaces the values and creates a new csv to upload

`write` - this runs when the data is uploaded. It uses the fieldMapping and the csv to correctly upload the data to the model.

`run_load_task` - this is the task that performs the database update. This can be run asynchronously or synchronously. For the current instance the async is not run as this causes issues when kubernetes pods need to talk to each other. 

## Methods

### `get_graphs`
#### Description
Retrieves all graph models, excluding system resource models and unpublished graphs, and orders them based on the current language.

#### Parameters
- `request`: The HTTP request object.

#### Returns
- `dict`: A dictionary with a success status and the retrieved graphs.

#### Example
```python
response = obj.get_graphs(request)
print(response)
```

---

### `get_nodes`
#### Description
Fetches nodes belonging to the specified graph and filters nodes that are part of top-level cards.

#### Parameters
- `request`: The HTTP request object containing a `graphid` in the POST data.

#### Returns
- `dict`: A dictionary with a success status and the filtered nodes.

#### Example
```python
response = obj.get_nodes(request)
print(response)
```

---

### `get_node_lookup`
#### Description
Caches and retrieves nodes for a given graph ID.

#### Parameters
- `graphid`: The ID of the graph.

#### Returns
- `QuerySet`: Cached nodes associated with the given graph ID.

#### Example
```python
nodes = obj.get_node_lookup(graphid)
print(nodes)
```

---

### `_data_info_in_process`
#### Description
Processes a CSV file for data validation and combines validation reports.

#### Parameters
- `csv_file`: The input CSV file as bytes.
- `only` (optional): A list of specific processors to use.
- `data` (optional): Additional data for mapping.

#### Returns
- `dict`: Serialized validation report.

#### Example
```python
validation = obj._data_info_in_process(csv_file, only=["date_checker"], data=mapping_data)
print(validation)
```

---

### `data_info`
#### Description
Handles in-process or external server-based validation of a CSV file.

#### Parameters
- `csv_file`: The input CSV file as bytes.
- `modules` (optional): A list of processors to use.
- `data` (optional): Additional data for mapping.

#### Returns
- `dict`: Validation data.

#### Example
```python
info = obj.data_info(csv_file.read(), modules=["resource_checker"], data=mapping)
print(info)
```

---

### `cli`
#### Description
Processes a source file using the ETL pipeline.

#### Parameters
- `source`: The path to the source file.

#### Returns
- `dict`: A success or error message depending on the processing outcome.

#### Example
```python
response = obj.cli(source="data/source.csv")
print(response)
```

---

### `process`
#### Description
Processes an uploaded CSV file and performs data validation.

#### Parameters
- `request`: The HTTP request object containing a file and data for validation.

#### Returns
- `dict`: The validation results.

#### Example
```python
response = obj.process(request)
print(response)
```

---

### `read`
#### Description
Reads a CSV or ZIP file, extracts rows, and retrieves load details if applicable.

#### Parameters
- `request` (optional): The HTTP request object containing the uploaded file.
- `source` (optional): The file path for reading the source file.

#### Returns
- `dict`: A dictionary containing CSV rows and metadata.

#### Example
```python
result = obj.read(source="data/input.csv")
print(result)
```

---

### `validate`
#### Description
Validates records in the staging table and collects error messages.

#### Parameters
- `loadid`: The ID of the load event.

#### Returns
- `dict`: Validation results.

#### Example
```python
validation_results = obj.validate(loadid="12345")
print(validation_results)
```

---

### `update_csv_data`
#### Description
Updates specific cells in a CSV file based on provided corrections and creates a new CSV file.

#### Parameters
- `request`: The HTTP request object containing file details, corrections, and other metadata.

#### Returns
- `dict`: A success message upon successful update.

#### Example
```python
update_result = obj.update_csv_data(request)
print(update_result)
```

---

### `write`
#### Description
Moves validated records from the staging table to the main database.

#### Parameters
- `request`: The HTTP request object containing graph ID, headers, field mapping, and file details.

#### Returns
- `dict`: A response indicating success or failure.

#### Example
```python
write_result = obj.write(request)
print(write_result)
```