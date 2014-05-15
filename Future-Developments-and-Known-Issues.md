### (Don't Hold Your Breath!)

* The currently hard-coded special treatment of my home station should be replaced by a home TIPLOC list in the config file.
* Provide the ability to subscribe to email reports about a specified station or train.
* System performance is gradually slowing as the database tables get bigger and bigger.  Program archdb will move redundant timetable information and old TRUST data into "archive" tables.  THE VERSION CURRENTLY IN GIT IS UNTESTED!
* The use of the schedule id field to link trust activations to schedules means that a reload of the timetable will break all historic train running records.  Instead, the CIF_schedule_UID should be used.
* Database transactions are performed without the proper capability for roll-back under error conditions.  This could result in inconsistent data.
* The ugly bodge that is <tt>sendreport</tt> means the system is able to email reports from a server without a functioning MTA, a design decision which was reached because I am too lazy to set one up properly.  This "feature" will probably be lost in a future build when I add support for multiple email addresses and the facility to subscribe to movement reports for a specified service.
* The <tt>service-report</tt> program produces its output in html, specifically designed for insertion into pages of my web site at http://nw-sparks.co.uk.  It is therefore unlikely to be of much use to anyone else without modification.  Nonetheless, it provides an example of how to process the database data and derive statistics.

### 2038 Bug
If the software is built on a standard 32 bit linux system it will probably suffer from the 2038 bug.

### Performance and Scalability
This topic is well outside my area of expertise, but I suspect the database arrangement I have chosen is too inefficient to be capable of supporting a public train running web site.  For example, I note from the open-sourced database details for opentraintimes, that timetable data is processed into a second set of tables which, if I understand correctly, have a separate record for each day a schedule runs.  This probably makes queries a lot more efficient.

To give an idea of the scale of the problem, I'm currently running the entire system on an admittedly low performance cheapo VPS.  To display a web page of one day's train departures with live running information for a small to medium station takes over a second, which is fine with the current user list of just me, but doesn't seem very scalable.