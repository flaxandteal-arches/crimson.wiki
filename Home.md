# Introduction

Crimson is an Arches instance that has been set up to test the new ETL Module 'Import Single CSV with Processing' (ISCwP) for the Bulk Data Manager.

The aim of this module is to improve the uploading process by providing better data analysis and error checking and allow for the conversion of data to provide a successful upload. 

The ISCwP breaks the upload process into 3 sections:

- Upload
- Processing
- Error Checking

On upload it provides a detailed analysis of the data in the CSV.
It will allow you to select the correct nodes for the columns as well as providing a auto select which implements a fuzzy search to match the nodes to columns.

The module then provides an error checking process. It will scan all dates, resources and concepts to check for any errors in the data.

For concepts and resources it will take the string input and search against the display names to find the appropriate ID.

It can then convert these into the ID for upload to ensure a successful upload without the user having to edit the CSV to have the ID values.

