The file `hdb-carparks.csv` contains a comma-separated list of HDB carparks in Singapore.

## Task 1

In `main.py`, write program code to read in the carpark details from `hdb-carparks.csv`, and store them in an appropriate data structure with the variable name `carpark_data`.

Use the `csv` module to do this.

## Task 2

Write a function, `export_csv(data)` that writes the data (as a list of records) to a CSV file.

Use the `csv` module to do this.

## Task 3

Write a function, `export_json(data)` that writes the data (as a list of records) to a JSON file.

Also write an accompanying function, `import_json(filename)`, that reads a JSON file and returns a list of records.

## Task 4

Write a function, `csv_to_json(csv_file)`, that takes a filename (in `.csv` format), and produces a JSON file (in `.json` format) in the same directory.

The CSV file is assumed to contain a header row.

## Task 5

Write a function, `json_to_csv(json_file)`, that takes a filename (in `.json` format), and produces a csv file (in `.csv` format) in the same directory.

The JSON file is assumed to contain a list of records, each record having the same keys in the same order.
