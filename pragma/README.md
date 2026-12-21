# Sqlite3 PRAGMA integrity_check example

Create an SQLite3 database on SPIFFS and execute `PRAGMA integrity_check`.   

# How to enable PRAGMA integrity_check

- Edit this file   
	```components/esp32-idf-sqlite3/config_ext.h.```   

- Comment out this define   
	```#define SQLITE_OMIT_INTEGRITY_CHECK          1```   

- Build this project   
	```idf.py flash monitor```   

- Logging   
	```
	I (376) main_task: Started on CPU0
	I (376) main_task: Calling app_main()
	I (376) MAIN: Initializing SPIFFS
	I (456) MAIN: Partition size: total: 896321, used: 17068
	Opened database successfully
	PRAGMA integrity_check
	Callback function called: integrity_check = ok

	Operation done successfully
	Time taken: 65787
	All Done
	I (536) main_task: Returned from app_main()

	Done
	```
