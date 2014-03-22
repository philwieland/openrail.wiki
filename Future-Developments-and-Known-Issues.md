### (Don't Hold Your Breath!)

* The currently hard-coded special treatment of my home station should be replaced by a home TIPLOC list in the config file.
* Provide the ability to subscribe to email reports about a specified station or train.
* System performance is gradually slowing as the database tables get bigger and bigger.  Program archdb will move redundant timetable information and old TRUST data into "archive" tables.  THE VERSION CURRENTLY IN GIT IS UNTESTED!
* The use of the schedule id field to link trust activations to schedules means that a reload of the timetable will break all historic train running records.  Instead, the CIF_schedule_UID should be used.
* A message queuing system for STOMP messages would allow database changes or outages to be handled without loss of train running data.
