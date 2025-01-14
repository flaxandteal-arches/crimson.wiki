## Description

The front end is built using Vue.js and utilises PrimeVue components to build most of the UI.
The module integrates in with the existing Bulk Data Manager which is built in Knockout.js. The Vue module utilises stores to help manage state between the Knockout and Vue applications.

The project is organised as so
```
ImportSingleCsvWithProcessing/
├── store/
│   ├── mainStore.js
│   ├── errorStore.js
│   └── ...
├── utils/
│   └── processTables.js
├── views/
│   ├── ErrorPreviewView.vue
│   ├── ProcessingView.vue
│   ├── TaskDetailsView.vue
│   ├── TaskStatusView.vue
│   ├── UploadView.vue
│   └── Errors/
│       ├── DateErrorView.vue
│       └── ErrorTableView.vue
├── components/
│   ├── MessageBox.vue
│   ├── Table.vue
│   └── Loading.vue
├── __init__.py
├── ImportSingleCsvWithProcessing
└── ...
```

### ImportSingleCsvWithProcessing

This view controls the top level tabs of the bulk data manager.
It will display different views depending on the state of the BDM.

### Task Detail View
When the 'Task Details' tab is selected this view will be displayed.

This has additional tabs set up to display the 'Upload', 'Processing' and 'Error' views.

### Task Status View
When the 'Task Status' tab is selected this view will be displayed.

It adds additional information above the error table which is controlled by the BDM.

### Processing View
This view shows the initial information about the CSV once it has been uploaded. It will generate a data table and pull basic information.

It also controls the table to select the correct nodes from the graph.

Several calls are made to the backend, for example:
```
store.submit("get_nodes", data)
```

This calls the `get_nodes` function from the backend and returns nodes for the graph.
The submit function is set in the store and can be used to access backend functions.

### Error Preview View
This controls the error tables. These are set up as tabs and controlled by the following object:
```
const cards = reactive([
	{
		title: "Resources",
		errorRows: errorState.resourceErrorRows,
		warningRows: errorState.resourceWarningRows,
		view: ErrorTableView,
		props: {
			showSuccess: true,
			successRows: errorState.resourceSuccessRows,
			warningRows: errorState.resourceWarningRows,
			errorRows: errorState.resourceErrorRows,
			headers: errorState.resourceHeaders
		}
	},
	{
		title: "Concepts",
		errorRows: errorState.conceptErrorRows,
		warningRows: errorState.conceptWarningRows,
		view: ErrorTableView,
		props: {
			showSuccess: true,
			successRows: errorState.conceptSuccessRows,
			warningRows: errorState.conceptWarningRows,
			errorRows: errorState.conceptErrorRows,
			headers: errorState.conceptHeaders
		}
	},
	{
		title: "Dates",
		errorRows: errorState.dateErrorRows,
		warningRows: errorState.dateWarningRows,
		view: ErrorTableView,
		props: {
			showSuccess: false,
			warningRows: errorState.dateWarningRows,
			errorRows: errorState.dateErrorRows,
			headers: errorState.dateHeaders
		}
	}
]);
```

Each card has:
`WarningRows`
`ErrorRows`
and an optional `SuccessRows `

These are all of datatype `Array`
The initial rows control the card count at the top of the page.
`props`are passed through to the to the applied component
`view` controls the component that is displayed when the tab is selected

`write` - This calls the back end function write and starts the process for the data upload

`ready` - This looks for a model and the mapping and sets a state to true or false. This is used to disable the upload button and validate the write function

## Error Table View
This is a Vue component that builds the Success, Warning and Error tables for the Error Preview View. 

It takes several props:
```
showSuccess: Boolean,
successRows: Array,
warningRows: Array,
errorRows: Array,
headers: Array
```
And has the option to disable the success table.

This uses a custom built `Table` component. This has been used over the PrimeVue `DataTable` as the PrimVue component was having issues dealing with large data sets.

## Upload View
The upload view controls the file upload and the resetting of the upload module.

`addFile` - this is called when the upload is run. It calls the read function in the back end

`getGraphs` - this grabs the graph information for the drop down. This again calls the backend

