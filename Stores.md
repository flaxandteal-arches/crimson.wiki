Here is the formatted document with consistent alignment of headings and sections:

---

## Stores

There are 2 stores for handling the state of the module:  
- The **main store** handles file data, tab states, processing tables, and selected graphs.  
- The **error store** handles the error data that is returned and any conversion of the data for the tables.

### Error Store

This module provides reactive state management and utility functions for processing and storing error, warning, and success data in a Vue.js application.

#### Overview

The `Error Store` uses Vue's `reactive` API to manage state related to error handling, including:

- **Error counts and totals**
- **Concept, resource, and date-specific data tables**
- **File conversion states**

It also provides methods for processing, updating, and resetting the data.

#### State Properties

##### Error Counts

- `**errorCounts**`: Number of current errors.
- `**totalErrors**`: Total number of errors encountered.

##### Data Tables

- `**infoTable**`: Stores general information entries.
- `**warningTable**`: Stores warning entries.
- `**errorTable**`: Stores error entries.

##### Concept Data

- `**conceptHeaders**`: Column headers for concept data.
- `**conceptSuccessRows**`: Rows where the match percentage is 100%.
- `**conceptErrorRows**`: Rows where the match percentage is 0%.
- `**conceptWarningRows**`: Rows where the match percentage is between 0 and 100%.

##### Resource Data

- `**resourceHeaders**`: Column headers for resource data.
- `**resourceSuccessRows**`: Rows where the match percentage is 100%.
- `**resourceErrorRows**`: Rows where the match percentage is 0%.
- `**resourceWarningRows**`: Rows where the match percentage is between 0 and 100%.

##### Date Data

- `**dateHeaders**`: Column headers for date-specific data.
- `**dateErrorRows**`: Rows without suggested values.
- `**dateWarningRows**`: Rows with suggested values.

##### File Conversion State

- `**fileConverted**`: Boolean indicating if the file conversion was successful.
- `**conversionError**`: Boolean indicating if there was an error during file conversion.

#### Methods

##### `processDates(table, code)`

Processes date-specific data from a table based on a given `code`.

###### Parameters:
- `**table**`: The table containing data entries.
- `**code**`: The category code for filtering entries.

###### Returns:
An object containing:
- `**headers**`: Array of column headers.
- `**warningRows**`: Rows with suggested values.
- `**errorRows**`: Rows without suggested values.

##### `processData(table, code)`

Processes general data from a table based on a given `code`.

###### Parameters:
- `**table**`: The table containing data entries.
- `**code**`: The category code for filtering entries.

###### Returns:
An object containing:
- `**headers**`: Array of column headers.
- `**successRows**`: Rows with 100% match percentage.
- `**warningRows**`: Rows with partial matches.
- `**errorRows**`: Rows with no matches.

##### `updateTables()`

Updates the state by processing and assigning data for concepts, resources, and dates.

##### `setInfoTable(data)`

Sets the `infoTable` state and updates tables.

###### Parameters:
- `**data**`: The new data to set. Defaults to an empty array.

##### `setWarningTable(data)`

Sets the `warningTable` state and updates tables.

###### Parameters:
- `**data**`: The new data to set. Defaults to an empty array.

##### `resetErrorStore()`

Resets all state properties to their initial values.

---

### Main Store

This module provides reactive state management and utility functions for managing ETL (Extract, Transform, Load) workflows in a Vue.js application.

#### Overview

The `ETL Manager Store` uses Vue's `reactive` API to manage state related to ETL processes, including:

- **File uploads and field mapping**
- **Data summaries and resource model selection**
- **Tab management and form data handling**

It also provides methods for submitting data to the backend and resetting the state.

#### State Properties

##### General State

- `**state**`: Current state of the ETL workflow (e.g., `details`, `process`).
- `**activeTab**`: Observable for tracking the active tab. This is set as an observable to interact with the Knockout Bulk Data Manager. This allows the tab switching to occur.
- `**detailsTab**`: Tracks the current sub-tab within the `details` state.
- `**isLoading**`: Boolean indicating if the application is performing a loading operation.

##### ETL State

- `**selectedLoadEvent**`: The currently selected load event.
- `**formData**`: `FormData` instance for submitting data to the backend.
- `**selectedResourceModel**`: The resource model selected by the user.
- `**fieldMapping**`: Array for mapping fields between source and target datasets.

##### File Details

- `**csvFileName**`: Name of the uploaded CSV file.
- `**hasHeaders**`: Boolean indicating if the file includes headers.
- `**file**`: The uploaded file object.
- `**fileInfo**`: Metadata about the uploaded file.
- `**csvArray**`: Array representation of the CSV data.

##### Summary Tables

- `**dataSummary**`: Array containing processed summary data.
- `**fileAdded**`: Boolean indicating if a file has been added.

##### Graph Models

- `**graphModels**`: Array of available graph models.

##### Load ID

- `**loadId**`: Unique identifier for the current load event.

#### Constants

- `**moduleId**`: Unique identifier for this module.

#### Methods

##### `getLoadId()`

Generates or retrieves a unique `loadId` for the current session.

##### `setActiveTab(tab)`

Sets the active tab in the UI.

###### Parameters:
- `**tab**`: The tab to set as active.

##### `setState(newState)`

Updates the current state of the ETL workflow.

###### Parameters:
- `**newState**`: The new state to set.

##### `setSelectedLoadEvent(event)`

Sets the currently selected load event.

###### Parameters:
- `**event**`: The selected load event.

##### `setDetailsTab(tab)`

Sets the current sub-tab in the `details` state.

###### Parameters:
- `**tab**`: The sub-tab to set as active.

##### `resetFormData()`

Resets the `formData` object to an empty `FormData` instance.

##### `populateFormData(additionalData)`

Populates the `formData` object with default and additional data.

###### Parameters:
- `**additionalData**`: Key-value pairs to append to the form data.

##### `resetStore()`

Resets all state properties to their initial values.

##### `submit(action, additionalData)`

Submits the `formData` to the backend.

###### Parameters:
- `**action**`: The action to perform (e.g., `process`, `validate`).
- `**additionalData**`: Key-value pairs to include in the form data.

###### Returns:
A `Promise` resolving to the response JSON.