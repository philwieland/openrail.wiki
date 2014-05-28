### Upgrading To Release V310

If upgrading to a release V310 or later from a previous version, a database change is required, as follows: <tt>ALTER TABLE cif_schedule_locations DROP id;</tt>

Regrettably, I was too lazy to automate this change.

If you are only experimenting, and have no desire to retain previous data, it is easier to simply drop all the tables in the database, and then go through the installation procedure again.
