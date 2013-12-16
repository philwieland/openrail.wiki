
sudo mkdir -p /var/log/garner
sudo mkdir -p /var/backup

cd into the directory where you've put all the source from GIT.

Create a file private.h containing the following private information:
#define DB_SERVER   "aaaaa"
#define DB_USER     "bbbbb"
#define DB_PASSWORD "ccccc"

#define NATIONAL_RAIL_USERNAME "ddddd"
#define NATIONAL_RAIL_PASSWORD "eeeee"

Edit an appropriate email address and mail server into sendreport.
Edit an appropriate username and password into dump-rail.

make


Set Up Empty Database
=====================

Use sudo mysql -p

CREATE DATABASE rail;
GRANT ALL ON rail.* TO bbbbb@xxxxx IDENTIFIED BY 'ccccc';
(Note that the tables within the database will be created by the programs as required.)


Create Timetable Database Updated Daily
=======================================

Import the location_data table, downloaded from  http://trains.barrycarlyon.co.uk/data/locations/  into the database.

./release corpusdb && ./release sendreport && ./release cifdb && ./release dump-rail

sudo corpusdb
sudo cifdb -r
sudo cifdb -a   (This last one takes ages.  Luckily you only have to do it once.)

Add root cron jobs as follows 

08 07 *  *  *        /usr/sbin/cifdb
50 00 21 *  *        /usr/sbin/corpusdb
22 00 *    *    *    /usr/sbin/dump-rail >/tmp/dump-rail.log 2>&1

You now have a timetable database updated daily, with a daily dump stored in /var/backup for backup purposes.

Add streamed VSTP and Train Movement Data
=========================================

sudo cp _etc_init.d_vstpdb  /etc/init.d/vstpdb
sudo cp _etc_init.d_trustdb /etc/init.d/trustdb
sudo update-rc.d trustdb defaults
sudo update-rc.d vstpdb defaults
sudo cp _etc_logrotate.d_garner /etc/logrotate.d/garner

./release vstpdb
./release trustdb


Set up apache
=============

See Apache-setup.txt

cd /etc/apache2/mods-enabled && sudo ln -s ../mods-available/rewrite.load rewrite.load
sudo htpasswd /etc/apache2/.htallpasswords <username> (Add -c switch if this is the first time.)
restart apache 

./release liverail

