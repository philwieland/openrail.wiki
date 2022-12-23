'''This release is currently under test'''

====Major Changes====
* Added new programs:
** manage.  A script to simplify management tasks such as starting daemons and monitoring log files. 
** ops.  A new web page to help with operational control of the system.
* The selection of which describers to process from the TD stream is controlled from a web page instead of being hard-coded.
====Upgrade Procedure====
To upgrade a live system running the previous release (X402), follow this procedure.  

Note that if you are not interested in historic data currently in your database, it would probably be easier to delete all the tables and then follow the installation procedure instead.

* Download all the files from GIT.
* <tt>make</tt>
* <tt>./release cifdb && ./release corpusdb && ./release archdb</tt>
* <tt>./release stompy</tt>
* Request stompy to pause the TRUST and TD streams by entering the following:
<pre>sudo echo td > /tmp/stompy.cmd
sudo pkill -SIGUSR1 ^stompy\$</pre>
(Or you can use the new manage utility.)
* <tt>./release vstpdb</tt>
* Monitor the vstpdb log file and you should see it upgrade the database.  This may take some time, wait until it is completed.
* Perform further database upgrades by running <tt>trust_movement_flags.sql</tt> into a mysql client.
** If an error about column correction_ind is reported it can be ignored.
* <tt>./release trustdb && ./release tddb && ./release liverail && ./release railquery && ./release livesig && ./release limed</tt>
* <tt>sudo mkdir /usr/lib/cgi-bin/secure</tt>
* <tt>./release ops</tt>
* Edit the apache config to add a new rewrite rule as follows:
<pre>RewriteRule     ^/rail/ops(.*)$       /usr/lib/cgi-bin/secure/ops.cgi [E=PARMS:$1]</pre>
* You may want to add password protection in apache to the new directory <tt>/usr/lib/cgi-bin/secure</tt> as this is intended for administrators only.
* Restart apache.





