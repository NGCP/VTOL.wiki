**parse_json():**

Searches the current directory for the .json file specified in the first command line argument; if the specified file is found, returns a dict of its contents. Otherwise, a FileNotFound exception is raised.
If no command line arguments are given, the function defaults to searching for "configs.json".

**configs.json:**

Text file that contains a set of key-value pairs in the form

{
   "keyA": valuea,
   "keyB": valueb,
   ...
   "keyX": valuex
}

where keys are strings and values are numbers, strings, booleans, etc.