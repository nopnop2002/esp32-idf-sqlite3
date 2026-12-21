# Sqlite3 PRAGMA integrity_check example

Create an SQLite3 database on SPIFFS and execute `PRAGMA integrity_check`.   

# How to enable PRAGMA integrity_check

- Edit this file   
	```components/esp32-idf-sqlite3/config_ext.h.```   

- Comment out this define   
	```#define SQLITE_OMIT_INTEGRITY_CHECK          1```   

