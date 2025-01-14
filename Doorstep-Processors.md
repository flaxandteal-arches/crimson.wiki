# Python Scripts

The idea behind writing these scripts is to automate the process of reading, processing, and analyzing data, while ensuring that the data is correctly formatted and prepared for further use, such as mapping or uploading. The core objective is to provide a structured, efficient approach to handling different data types, especially with datasets that might include mixed formats or errors.  
These scripts start by allowing seamless reading of various data formats (CSV, Excel) to ensure compatibility with the input data. Once the data is read, the focus shifts to identifying and processing relevant columns, such as dates, which may have different representations. The functions also ensure the data is processed and cleaned by addressing missing values, standardizing date formats, and handling mixed-format dates. By automating this process, the scripts help reduce manual effort, improve data consistency, and mitigate potential errors when integrating the data into a larger system or database.

## A. Data Preview

### detect_date_columns:
This function identifies columns that may contain date-related data by checking the column names for keywords like "date," "time," or "year." Then it applies regular expressions to match common date formats such as YYYY-MM-DD, MM/DD/YYYY, and others. If any columns contain date-like data, the function attempts to parse them using pd.to_datetime. If the parsing is successful, it logs these columns into a report object for further processing.

### data_info:
This function provides a detailed overview of the dataset. It generates summary statistics for both the numerical and categorical columns, checking for missing data and data types. It also calculates the percentage of missing values for each column and compiles this information into a structured report. This summary includes a merged table of missing data, data types, and categorical summaries, which is useful for understanding the general structure of the dataset.

### parse_dates:
This function standardizes any datetime columns in the DataFrame. If a column is detected to have datetime data types, it is converted to the yyyy-mm-dd format, ensuring consistency across the dataset. This conversion is done using pandas' strftime method, which formats the dates into a uniform string representation.

### read_dataset:
This function reads a dataset from a given file, supporting both, CSV and Excel formats. Depending on the file type (CSV or Excel), it loads the dataset into a pandas DataFrame. If the file format is unsupported, it raises an error, ensuring that only valid formats are processed.

### parse_mixed_dates:
This function attempts to parse date strings in various formats using dateutil.parser. If the date string cannot be parsed (due to an invalid format), it returns NaN, making the function robust against inconsistent date formats. This function is particularly useful for handling dates that may not follow a standard format.

### data_to_date:
This function processes a specified column containing mixed-format dates by first ensuring that the column is properly parsed. If the column isn't already in datetime format, the function applies the parse_mixed_dates function to convert the data into a consistent format. It also extracts the year from the date and stores it in a new column. Additionally, this function can filter the dataset by year if a specific year is provided.

### summarize_df:
This function generates a comprehensive summary of the dataset, providing key information about each column, such as its data type, the number of non-null values, the number of missing values, and the number of unique values. It aggregates this information into a DataFrame, giving a quick overview of the dataset’s structure, which is essential for understanding data quality and identifying potential issues.

**Overall Workflow:**  
The functions are designed to handle data processing steps such as handling mixed-format dates, summarizing data types and missing values, and reporting findings.  
The `rprt` object is used in multiple functions for logging or reporting, allowing for the aggregation of issues found during data processing.  
`parse_dates` and `data_to_date` ensure that date columns are properly standardized for further analysis.

## B. Date Checker

### detect_date_columns(df):
Identifies DataFrame columns likely to contain date-related information. It checks column names for date-related keywords and validates cell contents using regex for date formats. It also adds columns with numeric data resembling years and returns a list of detected date columns.

### convert_to_edtf(value):
Converts a value into an Extended Date/Time Format (EDTF) string which is compatible with Arches as it can deal with partial dates. It handles fractional years like "10.1978" and validates pre-existing EDTF strings. Then returns the original value if no conversion is needed.

### arches_guess(date, rprt, column_name, row, column):
Validates and converts a date into EDTF format for use in the Arches system. It checks if the input is already EDTF-compliant. Logs issues for unsupported formats, suggests conversions, and returns the validated or transformed date.

### check_date(df, rprt):
Checks a DataFrame for valid dates and logs issues. Detects date columns using `detect_date_columns` and validates and transforms dates in each detected column. Logs errors and suggested corrections in the report.

### max_unique_ratio(df):
Finds the column with the highest ratio of unique values. It calculates the number of unique values per column, identifies the column with the maximum unique ratio, and returns the column name, unique value count, & ratio.

### check_ids_unique(df, rprt):
Validates if the DataFrame contains one column with all unique entries. It checks for columns with unique and non-null values, and logs issues if multiple or no unique columns exist. Finally, suggests the column with the highest unique ratio for use as an identifier.

### check_character_blocks(csv, rprt):
Identifies Unicode character blocks used in string columns and logs unknown or unsupported types. Extracts character blocks from string columns, logs warnings for unknown or unsupported character blocks, and returns the report with character block details.

**Overall Workflow:**  
- Runs `detect_date_columns(df)` to identify columns likely containing dates.  
- Each date column uses `arches_guess` to validate and convert dates into EDTF format & log unsupported formats using `rprt.add_issue`.  
- Uses `check_ids_unique(df, rprt)` to validate if a unique identifier column exists & log issues, and suggests a column with the highest unique ratio.  
- Runs `check_character_blocks(df, rprt)` to identify and report unknown Unicode character blocks in string columns.  
- Collect and log all detected issues and suggested changes in `rprt`.  
- Return the updated report object (`rprt`) with all findings and recommendations.

## C. Concept Checker

### Concept Retrieval (get_concept_ids and get_concepts):
Retrieves concept IDs and labels from a database & formats them as dictionaries, and returns a list of concepts and their labels for matching purposes.

### Mapping Initialization (pull_mapping and initialise_mapping):
Extracts mapping details such as graph names, field names, and node names for columns containing "concept" or "concept-list" datatypes. These mappings drive subsequent matching operations.

### Column Filtering (filter_and_match_columns):
Identifies columns from the input dataframe with high proportions of entries meeting a word count threshold. Filters these columns for matching to the collection list.

### Fuzzy Matching (fuzzy_match_percentage):
Compares entries from a specified column with items in the collection list, calculating similarity percentages using SequenceMatcher.

### Match Results (match_column_entries_to_collection):
Matches column entries to the collection, creating a dataframe with match details (e.g., match percentage, closest match, row/column indices). Associates matched values with their concept IDs for further processing.

### Column Matching (col_match):
Iterates over all mapped field names, matching their entries to the collection and reporting results.

### Integration with Reporting (rprt):
Utilizes a reporting mechanism to log issues and summarize mapping results for debugging and review.

**Overall Workflow:**  
- Uses `get_concept_ids` to fetch concepts (id, value) from the database. Structures the data using `get_concepts` into `collections_df` (concept values) and `col_df` (concept values with IDs).  
- Extracts mapping information from the input JSON (graph_name, field_names, node_names) using `pull_mapping`.  
- Uses `filter_and_match_columns` to identify columns in the input data that meet the criteria (e.g., max words per cell, threshold percentage of valid cells) & prepares a list of filtered column names for fuzzy matching.  
- For each filtered column, it compares its entries against `collections_df` using fuzzy matching & calculates match percentages for each concept collection.  
- Uses `match_column_entries_to_collection` to find the closest match for each entry in the column & includes the match percentage, closest match ID, and row/column indices.  
- Maps the closest matches to their corresponding concept IDs from `col_df`. Uses `rprt.add_issue` to log detailed mapping summaries for each column and overall results and summaries match with their percentages and associated concepts.  
- Delivers the final structured output containing Column names, original entries, closest matches, match percentages, match IDs, and row/column indices.

## D. Resource Checker

### pull_mapping_resource(data):
This function extracts information about a graph (name and ID) and generates a list of mappings. Each mapping corresponds to specific fields and nodes in the input data, filtered by certain datatypes ("resource" or "resource-instance"). It queries a database (Node.objects) to retrieve additional graphid details. The output includes the graph name, graph ID, and mappings as a list of dictionaries.

### get_resources(graph_id) & extract_names(rprt, resource_options):
Fetches resource objects associated with a given graph_id from a database and returns them as a list.  
Extracts resource names and UUIDs from resource_options. The output is a list of dictionaries with the name, UUID, and the original resource object.

### fuzzy_match_column(rprt, data_column, resource_options, column_index):
Performs fuzzy matching on entries from a column in the dataset against the list of resource names. This operation uses the fuzzywuzzy library to calculate the match score and returns a DataFrame with the original entries, the matched resource name, the match score, and the associated UUID.

### resource_check(data, rprt):
This function orchestrates the entire resource-matching process by iterating over the mappings, applying `fuzzy_match_column` on the columns, and logging the results using `rprt.add_issue`. It provides a detailed overview of matching results and logs any issues identified during the process.

**Overall Workflow:**  
- Calls `pull_mapping_resource` to extract graph-related data and resource details for each mapping.  
- Fetches resources using `get_resources` and applies `fuzzy_match_column` for each relevant column.  
- Logs match results, issues, and suggestions for improvements using the `rprt` object.  
- Summarizes all findings in the report (`rprt`) and returns it for further review or processing. 
