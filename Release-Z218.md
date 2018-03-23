====Major Changes====
* Added new programs:
** manage.  A script to simplify management tasks such as starting daemons and monitoring log files. 
** ops.  A new web page to help with operational control of the system.
====Upgrade Procedure====
To upgrade a live system running the previous release (X402):
* Download all the files from GIT.
* <tt>make</tt>
* ./release cifdb && ./release corpusdb && ./release archdb
* ./release stompy
* Command stompy to pause the TRUST and TD streams by entering the following:
<pre>sudo echo td > /tmp/stompy.cmd
sudo pkill -SIGUSR1 ^stompy\$</pre>
(Or you can use the new manage utility.)
* ./release vstpdb
* Monitor the vstpdb log file and you should see it upgrade the database.  This may take some time, wait until it is completed.
* Perform further database upgrades by running <tt>trust_movement_flags.sql</tt> into a mysql client.
** If an error about table correction_ind is reported it can be ignored.
* ./release trustdb && ./release tddb && ./release liverail && ./release railquery  && ./release limed
* <tt>sudo mkdir /usr/lib/cgi-bin/secure</tt>
* ./release ops
* Edit the apache config to add a new rewrite rule as follows:
<pre>RewriteRule     ^/rail/ops(.*)$       /usr/lib/cgi-bin/secure/ops.cgi [E=PARMS:$1]</pre>
* You may want to add password protection in apache to the new directory <tt>/usr/lib/cgi-bin/secure</tt> as this is intended for admins only.
* Restart apache.





* <tt>./release stompy && ./release cifdb && ./release corpusdb && ./release archdb && ./release vstpdb && ./release trustdb && ./release tddb && ./release livesig && ./release liverail && ./release railquery  && ./release limed</tt>
====Full List Of Changes====
SVN revision 787
* archdb
** Added -d option, to delete records instead of archiving.
** Better reporting of abort due to disc space.
** Handle change en route records.
* cifdb
** On failing to unzip, cat some of the file to hopefully show error message.
** Merge -r and -a into one operation -a for full timetable.  There's no point in them being separate.
** Huyton report controlled by config option "huyton_reports".
** Detect misdelivered full instead of incremental file, and reject it.
** Log redirect URL.
** Extended timeouts after user reports of downloads timing out.
** Deleted schedules are included in home station report.
** Where a schedule which has a deduced headcode is altered or overlaid, add the same deduced headcode to the new schedule.
** Switch to downloading raw CIF files instead of JSON format.
** Collect change en route records.
* jsondb
** New program.

* liverail
** Where location is not a timing reporting point for a train, deduce whether train has passed, and time.
** Remove redundant Huyton special mode.
** Bug: A train off-route will always be indicated as on time.  The "var" field is not valid when off-route, so display "Off route" instead.
** Handling for the TRUST messages previously ignored.  (Change id and Change origin.)  Display them on the schedule page with the rest of the live data.
** Handle change en route records.

* livesig 
** Don't update if display is hidden.
** Existence of maps is no longer hard-coded, but is determined at run time.
** Translating berth contents to train details:
*** Some non-headcode berth contents decoded.  e.g. *319 to "Class 319 Unit." etc.
*** Translate from real headcode to obfuscated headcode using the obfuscation lookup table before searching database.
*** Decode nnnn to allocated service.

* trustdb
** New config option "trustdb_no_deduce_act" disables the cpu-intensive process of deducing activations.
** Deferred activation system handles a race condition when a VSTP schedule is created (In vstpdb) and activated (In trustdb) simultaneously.
** Log message receive timeout alarm and clear.
** Deduced headcode only changes a previous deduced headcode if that is status A (Automatic)
** If an activation contains an obfuscated headcode and the matching schedule contains a true headcode in the signalling_id or deduced_headcode columns, add the translation to the obfuscation lookup table.
*** Then delete all entries older than 18 hours in the obfuscation lookup table.
** Detect and better handle activation of cancelled schedules.  This is BAU so don't log it.
** Bug:  "Deduced schedule 4708753 already has an activation recorded" is wrong where movement is old.  Ignore movements older than 8 hours.
** Deduced activation should update obfuscation table in the same way as a normal activation does.
** Revised deduced activation search, more precise checking of times.

* vstpdb
** Huyton reports controlled by config option "huyton_reports".
** Huyton reports include time at Huyton.
** Port in Deduced Headcode function from cifdb.

* tddb
** Bug: Address out of range error report fails to identify describer.
** Remove the MINOR alarms for unexpected berth changes, too many of these are BAU.
** Translate obfuscated headcode to true headcode using the obfuscation lookup table before recording berth value in the database.
** Blanking of all berths on feed failure removed, as this loses long-standing berth values.

* limed
** New program.