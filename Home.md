Welcome to the Amorphe wiki!

Amorphe is a project I've been thinking about for nearly 30 years. A dynamic app that reads the database and generates forms and fields on the fly. This has recently gained more prominence in my thinking as some customers and my current employer retire applications and keep the database in archive mode. It might be nice to have a generic front end to allow exploration of the data.

* 0.01 read the database and generated fields. Completely dynamic, no database of it's own. But it was one giant loop within loop within loop within loop that was very unwieldy.
* 0.02 broke up the code into slightly more proper objects, also added a database to store settings.
* 0.03 continued with better objectification. Also stored more metadata for better customization of the front end.