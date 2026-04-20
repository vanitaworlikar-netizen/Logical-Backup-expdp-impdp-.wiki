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

1. High Speed Performance – Faster than traditional export/import (uses parallel processing)
2. Parallel Processing – Multiple jobs run simultaneously
3. Object-Level Backup – Export/Import specific tables, schema, or full database
4. Network Mode – Direct transfer between databases without dump file

***
**RMAN uses the control file as its repository to store backup information and supports both hot and cold backups, while logical backup (expdp/impdp) is object-level and mainly works as a hot backup.**

***
**I created a new physical directory named /u01/expbackup using the mkdir command and verified that it was successfully created and is currently empty by listing its contents with the ls -l command in a second terminal**

<img width="764" height="96" alt="image" src="https://github.com/user-attachments/assets/dc86e854-74f7-4e2c-9c31-b17d21f26d9b" />

***

**I created a logical directory object named EXP_BACKUP in Oracle using the CREATE DIRECTORY command from the first terminal, pointing to the physical path /u01/expbackup, which will be used for storing backup dump files**

<img width="769" height="486" alt="image" src="https://github.com/user-attachments/assets/b62c0817-6fbc-4484-aeb7-3e3b6c386c73" />

***

**The DBA_DIRECTORIES view is used to check all directories available in the database, along with their names and physical paths.**

<img width="800" height="141" alt="image" src="https://github.com/user-attachments/assets/815b6fe0-bfc5-4556-b2b0-7208b1db4187" />

<img width="995" height="503" alt="image" src="https://github.com/user-attachments/assets/67698bfa-dc22-4bf9-8266-ed0e2db9ad16" />

***

**The SYSTEM user password was changed using the ALTER USER command, and read and write privileges on the directory ORACLE_BACKUP were successfully granted to the SYSTEM user.**

<img width="771" height="183" alt="image" src="https://github.com/user-attachments/assets/56727d0f-32d2-418e-bbe2-98e9b8ac6297" />

***
****The full database export was successfully completed using Data Pump utility with parallel processing, and the dump file was generated without errors.****

<img width="995" height="500" alt="image" src="https://github.com/user-attachments/assets/befdf3a5-188e-4d5b-b8ed-a62c5ecce2c0" />

<img width="994" height="488" alt="image" src="https://github.com/user-attachments/assets/1e0970f3-5d79-4a3a-a11b-e943a8891924" />

***

****After switching to a second terminal, the dump file and log file were successfully verified in /u01/oraclebackup/. This confirms that the Data Pump export operation was completed successfully without errors****

<img width="961" height="114" alt="image" src="https://github.com/user-attachments/assets/a2aa8c95-7fa4-4951-9974-1c6d41aa50df" />

***
****This command was used to open and view the log file, allowing verification of the Data Pump export process and checking for any errors.****

<img width="993" height="24" alt="image" src="https://github.com/user-attachments/assets/2e8d45c0-edc0-490c-83af-28c843aa13d2" />

<img width="1030" height="505" alt="image" src="https://github.com/user-attachments/assets/7ea724ac-863a-4208-aaad-43d276d98f22" />

***
**Data Pump dump files are binary in nature and cannot be viewed directly.**

<img width="910" height="21" alt="image" src="https://github.com/user-attachments/assets/ddb85c8c-ba08-4216-8988-deeb6b99e633" />

***

**The expdp command was executed to perform a schema-level logical backup of the HR schema, generating a dump file and log file with parallel processing enabled**

<img width="988" height="493" alt="image" src="https://github.com/user-attachments/assets/067a5137-886d-4da3-9844-491097d328e7" />
<img width="995" height="501" alt="image" src="https://github.com/user-attachments/assets/7a3b7ae9-7f44-4ff8-b340-d8c424dc02bd" />

***
**After switching to the second terminal, this command was executed to verify the contents of the backup directory, and the output confirms that both full database and schema-level export dump files along with their respective log files were successfully created.**

<img width="972" height="132" alt="image" src="https://github.com/user-attachments/assets/d6f9645d-5ee6-40a9-b4be-89bfc29d51bd" />

***
**A single table backup was taken using the expdp utility by using the TABLES parameter, which exports only the required table into a dump file along with a log file for verification.**

<img width="1005" height="497" alt="image" src="https://github.com/user-attachments/assets/eadf0010-6381-459d-a75d-b8ba63c70123" />

***
**After switching to the second terminal, the backup directory /u01/oraclebackup/ is properly configured and contains successful Oracle Data Pump exports, including full database, schema-level, and table-level backups. Each export has its corresponding .dmp file (data backup) and .log file (execution details), confirming that all backup jobs were completed successfully with proper logging.**

<img width="978" height="174" alt="image" src="https://github.com/user-attachments/assets/f51b3d3e-e5df-4a5c-8022-1c152614cfe3" />

***
**The USERS tablespace was successfully exported using Oracle Data Pump. Both dump and log files were created in the specified directory, confirming a successful and complete backup operation.**

<img width="1022" height="479" alt="image" src="https://github.com/user-attachments/assets/0dbfd128-fa03-41a2-bbc4-21bec22a1026" />

***
**After switching to the second terminal,All Data Pump export dump files and log files were successfully generated and verified in /u01/expbackup/. This confirms that full, schema, table, and tablespace exports were completed successfully..**

<img width="985" height="204" alt="image" src="https://github.com/user-attachments/assets/82f69a85-7857-4cf8-bb06-c67906f18147" />

***
**The HR.EMPLOYEES table was successfully exported using Oracle Data Pump with a query filter. The corrected syntax ensured proper execution and accurate extraction of only the required records, confirming a successful conditional backup.**

<img width="1008" height="477" alt="image" src="https://github.com/user-attachments/assets/5eeab223-1fc9-47ae-b551-681041e89901" />

***
**After switching to the second terminal, All Data Pump export files and log files were successfully generated and verified in /u01/expbackup/. This confirms that full, schema, table, tablespace, and query-based exports were completed successfully.**

<img width="1002" height="240" alt="image" src="https://github.com/user-attachments/assets/33444be5-3786-4e91-8f06-1308c7312c10" />

***

**The HR.EMPLOYEES and HR.DEPARTMENTS tables were successfully exported using Oracle Data Pump with query filters. The export job executed correctly with conditional data extraction (salary < 8000 for employees and department_id < 100 for departments). The dump file was created successfully at /u01/oraclebackup/oracle_multiquery.dmp, and the job completed without errors, confirming a successful filtered backup operation.**

<img width="906" height="497" alt="image" src="https://github.com/user-attachments/assets/d8c9e998-82db-4728-bf33-10900a49a751" />

***
**The HR.EMPLOYEES table was exported successfully using a parameter file (oracle.par) with a query filter. The export executed without errors, but 0 rows were exported due to the condition (first_name LIKE 'p%') not matching any records. The dump file was created at /u01/oraclebackup/par_query1.dmp, confirming successful execution of a conditional export.**

<img width="910" height="22" alt="image" src="https://github.com/user-attachments/assets/5a94a7bc-3835-4c1d-9e0a-1496c6e3959b" />

<img width="911" height="502" alt="image" src="https://github.com/user-attachments/assets/71f42039-b8ae-4c51-bd73-58dc3f6277af" />

<img width="918" height="490" alt="image" src="https://github.com/user-attachments/assets/89e49f48-c175-4186-923f-03845eeccbaa" />

***
**After switching to the first terminal,the /u01/oraclebackup directory was verified successfully using the ls -l command. It contains multiple Oracle Data Pump dump files (.dmp) and corresponding log files (.log) for full, schema, table, tablespace, and query-based backups. The presence of files like oracle_full.dmp, oracle_schema.dmp, oracle_multiquery.dmp, and par_query1.dmp confirms that various backup operations were executed successfully and stored in the designated directory.**

<img width="893" height="316" alt="image" src="https://github.com/user-attachments/assets/f7f51608-5da5-4ed8-b7ad-31a43872a622" />
