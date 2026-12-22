# Sqlite3 PRAGMA example

Create an SQLite3 database on SPIFFS and execute `PRAGMA`.   

# How to enable PRAGMA integrity_check

- Edit this file   
	```components/esp32-idf-sqlite3/config_ext.h.```   

- Comment out this define   
	```#define SQLITE_OMIT_INTEGRITY_CHECK          1```   
	```#define SQLITE_OMIT_SCHEMA_PRAGMAS           1```   

- Build this project   
	```idf.py flash monitor```   

#  Logging   
```
Opened database successfully
CREATE TABLE IF NOT EXISTS user (name text, age integer, address text);
Operation done successfully
Time taken: 169190
CREATE INDEX IF NOT EXISTS nameindex on user(name);
Operation done successfully
Time taken: 111189

----- Execute PRAGMA integrity_check -----
PRAGMA integrity_check
Callback function called: integrity_check = ok

Operation done successfully
Time taken: 18112

----- Execute PRAGMA table_info -----
PRAGMA table_info(user)
Callback function called: cid = 0
name = name
type = text
notnull = 0
dflt_value = NULL
pk = 0

Callback function called: cid = 1
name = age
type = integer
notnull = 0
dflt_value = NULL
pk = 0

Callback function called: cid = 2
name = address
type = text
notnull = 0
dflt_value = NULL
pk = 0

Operation done successfully
Time taken: 29778

----- Execute PRAGMA index_list -----
PRAGMA index_list(user)
Callback function called: seq = 0
name = nameindex
unique = 0
origin = c
partial = 0

Operation done successfully
Time taken: 10508
All Done
```
