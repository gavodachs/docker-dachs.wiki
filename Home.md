# DaCHS on Docker

Here go the lines about encapsulating DaCHS in Docker container(s).

Dachs is composed by two living blocks: the (1) data access interface consulting a (2) Postgres database. Not all data is stored in the sql-db, but instead reside in files within Dachs directories tree. Typically, those files -- which we can say _connect_ both running blocks -- are placed inside Dachs's ``GAVO_ROOT/inputs``.