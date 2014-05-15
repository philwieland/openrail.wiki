If upgrading a running system to a release V512 or later from a previous release, use the following procedure to minimise data loss.  The introduction of stompy means that the subscription name we use on the STOMP feeds will change, so we cannot use the five minute window provided by the STOMP server.  There will be a brief moment when data may be lost.

* Pull the new code and make as usual.
* <tt>sudo cp _etc_init.d_stompy /etc/init.d/stompy</tt>
* The next three steps are time critical, I suggest you perform them at two in the morning:
* sudo /etc/init.d/vstpdb stop
* sudo /etc/init.d/trustdb stop
* ./release stompy
* Examine the log file /var/log/garner/stompy.log, to confirm that stompy is running OK.
* The remainder of the process is not time critical, as stompy is now collecting and spooling the data streams.
* sudo cp _etc_init.d_vstpdb /etc/init.d/vstpdb
* sudo cp _etc_init.d_trustdb /etc/init.d/trustdb
* ./release vstpdb
* ./release trustdb
* ./release cifdb
* ./release corpusdb
* ./release liverail
* sudo update-rc.d stompy defaults