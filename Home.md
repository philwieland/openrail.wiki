A suite of programmes to collect and analyse open rail data.

* cifdb - Fetch the full timetable and daily timetable updates and record in database.
* stompy - A STOMP intermediary which spools received data if vstpdb and/or trustdb are unable to process it.
* vstpdb - Collect VSTP timetable updates and record in database.
* trustdb - Collect train movement reports and record in database.
* liverail - Web display.
* service-report - Provide a report on the quality of the passenger train service at a specified station.

For more details see the [[Notes]] page.

For installation advice see [[Installation Procedure]].

See also [[Future Developments and Known Issues]].

### Upgrading To Release V310 ###
If upgrading to a release V310 or later from a previous version, a database change is required, as follows:
`ALTER TABLE cif_schedule_locations DROP id;`

Regrettably, I was too lazy to automate this change.

### Upgrading To Release V512 ###
If operating a live system, see the upgrade procedure [[Upgrade to V512]] to avoid data loss.