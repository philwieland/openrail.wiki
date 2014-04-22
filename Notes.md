This whole set of software is very much a work in progress, and will be updated at the author's convenience.  It should be considered as example code to help you build an open rail data system, rather than as a fully-functioning product - Although it does pretty much work out of the box.

The ugly bodge that is <tt>sendreport</tt> means the system is able to email reports from a server without a functioning MTA, a design decision which was reached because I am too lazy to set one up properly.  This "feature" will probably be lost in a future build when I add support for multiple email addresses and the facility to subscribe to movement reports for a specified service.

The <tt>service-report</tt> program produces its output in html, specifically designed for insertion into pages of my web site at http://nw-sparks.co.uk.  It is therefore unlikely to be of much use to anyone else without modification.

### 2038 Bug
If the software is built on a standard 32 bit linux system it will probably suffer from the 2038 bug.