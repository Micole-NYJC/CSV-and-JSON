# Modules for importing and exporting data

The process of converting an object to text data is known as **serialisation**.  
The process of converting text data to an object is known as **deserialisation**.  

In Python, we can manually serialise or deserialise data using [IOStream objects](https://docs.python.org/3/library/io.html).  
The simplest way to get an IOStream object is to use the built-in `open()` function.

    >>> f = open('test.txt', 'w')
    >>> type(f)
    <class '_io.TextIOWrapper'>

With an IOStream object `f`, we write data to a file using the `f.write()` method, and read data from a file using the `f.read()` method (or other related methods).

**Note:** The variable name `f` is commonly used for brevity, but you can use other, longer suitable variable names as well.

Python also provides importable modules to ease the serialisation of data to and deserialisation of data from some commonly used formats. Two of the most commonly used modules are `csv` and `json`. These are text-based formats that allow object data to be written out in CSV and JSON, which are readable text-based formats.

## CSV format

CSV stands for **Comma-Separated Values**.
This format is commonly used for table exports, for data science, etc.
- All data is exported as text only; type conversions are implicit (i.e. guessed).
- Strings may be quoted if they contain restricted characters (e.g. commas).
- Does not support arrays

**Format example**

    student_name,enrollment_year,class
    "Student1",2020,2004
    "Student2",2020,2005
    "Student3",2020,2005
    ...

## JSON format

JSON stands for **JavaScript Object Notation**.
This format is commonly used for exporting more complex data. It is a common data exchange format in web programming.
- Basic data types, including arrays and objects (documents) are supported
- JSON data tends to occupy more space

**Format example**

    [{"student_name": "Student1",
      "enrollment_year": 2020,
      "class": "2004"},
     {"student_name": "Student2",
      "enrollment_year": 2020,
      "class": "2005"},
    ...
    ]

## Using csv in Python

The `csv` module provides `reader()` and `writer()` functions.

These functions return an **iterable** object. An iterable is an object that can be looped over (e.g. with a `for` loop).  
A Python list is an iterable, but an iterable need not be a list.

The reader iterable, when used in a loop, returns a list in each iteration. The list contains a **row** of information, coming from the next **line** in the file. (So we think of lines represented as a string, and a row represented as a tuple or list.)

**Note:** `open()` should be called with the optional argument `newline=''` (See [this Stackoverflow answer](https://stackoverflow.com/a/3191811) for a detailed explanation)

Official documentation for csv module: https://docs.python.org/3/library/csv.html

### Reading rows with csv

Reading rows with `csv` module:
```python
import csv
with open('data.csv', 'r', newline='') as f:
    csv_iterable = csv.reader(f)
    for row in csv_iterable:
        # each row is a list of elements
        ...
```

A more condensed form:
```python
import csv
with open('data.csv', 'r', newline='') as f:
    for row in csv.reader(f):
        # each row is a list of elements
        ...
```

### Using csv to write rows

Writing rows with `csv` module:
```python
import csv
with open('data.csv', 'w', newline='') as f:
    dict_writer = csv.writer(f)
    # If you want to write a header row first,
    # that needs to be done at this point.
    # A header row is treated like any other row.
    for row in rows:
        # each row element is a list or tuple of str
        dict_writer.writerow(row)
```


### Reading records with csv

The `csv` module also provides a `DictReader` class that makes it easy to obtain each row as a dictionary, with column headers as row keys. Such rows are called **records**: structured data formats that label each item of information (typically in a suitable format such as a Python dict).

Reading records with `csv` module:
```python
import csv
with open('data.csv', 'r', newline='') as f:
    # The csv file is assumed to have a header row
    for record in csv.DictReader(f):
        # each record is a dict with column headers as keys
        ...
```

### Using csv to write records to csv

Writing records with `csv` module:
```python
import csv
with open('data.csv', 'w', newline='') as f:
    # DictWriter requires a list of header names.
    # These can be generated from the .keys() method
    # of the row dict, and converted to a list
    fieldnames = ['key1', 'key2']
    dw = csv.DictWriter(f, fieldnames=fieldnames)
    dw.writeheader()
    for record in records:
        # each row element is a dict
        dw.writerow(row)
```



## Using json with files in Python

The `json` module provides `load()` and `dump()` functions.
- `load()` deserialises data from a JSON file to a Python dict
- `dump()` serialises a Python object to a JSON file.

The JSON format must be represented in Unicode, with UTF-8 being the recommended default encoding.

### Using json to load from a file

Deserialising with `json` module:
```python
import json
with open('data.json', 'r', encoding='utf-8') as f:
    # data from data.json is deserialised into data_dict
    data_dict = json.load(f)
```

### Using json to write to a file

Serialising with `json` module:
```python
import json
with open('data.json', 'w', encoding='utf-8') as f:
    # obj is a list or dict (which can contain
    # nested lists/dicts)
    # data from obj is serialised into data.json
    json.dump(obj, f)
```

For a more human-readable file:
```python
import json
with open('data.json', 'w', encoding='utf-8') as f:
    json.dump(obj, f, indent=4)
```

### Using json with strings in Python

The `json` module also provides `loads()` and `dumps()` functions.
- `loads()` deserialises data from a JSON-encoded string to a Python dict/list.
- `dumps()` serialises a Python dict/list to a JSON-encoded string.

The JSON format must be represented in Unicode, with UTF-8 being the recommended default encoding.

### Using json to write to a string

Serialising with `json` module:
```python
import json
# data, a list/dict, is serialised into json_str
json_str = json.dumps(data)
```

### Using json to load from a string

Deserialising with `json` module:
```python
import json
# data from json_str is deserialised into data, a list/dict
data = json.loads(json_str)
```
