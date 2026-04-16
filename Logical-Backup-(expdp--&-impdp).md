**What is Logical Backup?**

Logical backup in Oracle Database is taken using expdp. It saves database objects like tables and schemas into a dump file. This file cannot be read like a normal SQL file and can only be restored using impdp.

RMAN physical backup works at the file level. It takes backup of full database files like datafiles, control files, and redo logs. It cannot take backup of a single table or a specific schema.

* **expdp = Export (Backup)**

* **impdp = Import (Restore)**

***

**What is the difference between Logical Backup and Physical Backup?**

<img width="492" height="219" alt="image" src="https://github.com/user-attachments/assets/4755fad4-2d70-4ab1-b0d3-d27680daffbc" />

***

**What is the difference between User and Schema**

* User = Login account (person who connects to database)
* Schema = Objects (tables,data) owned by that user

When a user is created, a schema is automatically created with the same name.

***
**What is the added features in Data Pump (expdp / impdp)?**

1. High Speed Performance : Data Pump is much faster than traditional exp/imp because it uses parallel processing.

2. Parallel Processing : It can run multiple jobs at the same time to speed up export and import.

3. Object-Level Backup (Single table,Schema,Entire database,Specific objects only)

4. Network Mode Export : We can directly transfer data from one database to another without storing dump file locally.

***
**RMAN uses the control file as its repository to store backup information and supports both hot and cold backups, while logical backup (expdp/impdp) is object-level and mainly works as a hot backup.**

***
**The directory /u01/oracle was created successfully using the mkdir command. After that, the ls -l command was used to verify the directory, and the output confirms that the directory exists and is currently empty in second terminal** **(Physcial directory)**

<img width="757" height="100" alt="image" src="https://github.com/user-attachments/assets/b15cefe0-928e-4b98-acb3-667f80aac3cc" />

