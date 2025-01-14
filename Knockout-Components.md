## import_single_csv_with_processing.js
This is the registered view model for the Knockout part of the ETL module.

This imports the main store to allow the Vue state to be updated.

This is where the activeTab observable is set in the store. This allows us to change to the Task Status tab when we click upload in the module.

## import_single_csv_with_processing.htm
This is the Knockout template. Here we mount are Vue app onto a div to be displayed.

There are 2 blocks because the error table on the Task Status tab is still controlled by the knockout bulk data manager. Having 2 blocks allows us to control what information is shown from the original knockout templates but still mount our Vue app into the same place.