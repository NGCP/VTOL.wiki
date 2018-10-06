**parse_json():**

Searches the current directory for configs.json; if configs.json is found, returns a dict of configs.json's contents. Otherwise, a FileNotFound exception is raised.

**configs.json:**

Text file that contains a set of key-value pairs in the form

{\n
   "keyA": valuea,\n
   "keyB": valueb,\n
   ...
   "keyX": valuex\n
}\n

where keys are strings and values are numbers, strings, booleans, etc.