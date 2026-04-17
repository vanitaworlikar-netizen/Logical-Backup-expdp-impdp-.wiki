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

<img width="746" height="89" alt="image" src="https://github.com/user-attachments/assets/b4edbf42-a6cf-4af7-a951-810860cd16bc" />

***

**In a second terminal session, I opened SQL*Plus, logged in as SYSDBA, and created a logical directory object named ORACLE_BACKUP pointing to the physical path /u01/oraclebackup for data export and import operations**

<img width="796" height="597" alt="image" src="https://github.com/user-attachments/assets/2da427fc-3350-4ce9-9a39-3ba71e3d8ae2" />

***

**The DBA_DIRECTORIES view is used to check all directories available in the database, along with their names and physical paths.**

<img width="800" height="141" alt="image" src="https://github.com/user-attachments/assets/815b6fe0-bfc5-4556-b2b0-7208b1db4187" />

<img width="797" height="491" alt="image" src="https://github.com/user-attachments/assets/aae030ef-7e86-42c7-b0a3-3d1c1ed797cc" />

***
**The SYSTEM user password was changed using the ALTER USER command, and read and write privileges on the directory ORACLE_BACKUP were successfully granted to the SYSTEM user.**

<img width="771" height="183" alt="image" src="https://github.com/user-attachments/assets/56727d0f-32d2-418e-bbe2-98e9b8ac6297" />

***
****A full database logical backup was performed using Oracle Data Pump (expdp). A directory was created and required permissions were granted. The expdp command with full=y was used to export all database objects into a dump file, along with a log file for tracking, and parallel processing was used to improve performance****

<img width="801" height="481" alt="image" src="https://github.com/user-attachments/assets/8fe7a20d-26eb-4326-b36c-6ce89761b15e" />

<img width="806" height="455" alt="image" src="https://github.com/user-attachments/assets/19d631ac-fda3-49e9-a2ca-17ac6d36a1e7" />

**
****After switching to the first terminal, the ls -l /u01/oraclebackup/ command was executed to verify the contents of the physical directory, confirming the presence of the export dump file and log file.****

<img width="755" height="79" alt="image" src="https://github.com/user-attachments/assets/0e37af37-f366-4bcc-97f7-b1559304f57a" />

***
****This command was used to open and view the log file, allowing verification of the Data Pump export process and checking for any errors.****

<img width="793" height="51" alt="image" src="https://github.com/user-attachments/assets/58560e62-7e37-4c38-96b1-c88109df1b6c" />

<img width="836" height="493" alt="image" src="https://github.com/user-attachments/assets/ca96942e-5688-49ee-bfec-59e5f16314ff" />

***
**The expdp command was executed to perform a schema-level logical backup of the HR schema, generating a dump file and log file with parallel processing enabled**

<img width="815" height="494" alt="image" src="https://github.com/user-attachments/assets/75fe0cf3-a7ce-4155-bfea-0877faf827b0" />
<img width="806" height="497" alt="image" src="https://github.com/user-attachments/assets/f7b2c007-3bf1-47b1-9584-5eb2fc1bd6a3" />

***
**After switching to the first terminal, this command was executed to verify the contents of the backup directory, and the output confirms that both full database and schema-level export dump files along with their respective log files were successfully created.**

<img width="814" height="166" alt="image" src="https://github.com/user-attachments/assets/dfa837ec-b5b3-4b12-8fc5-6747f39f2eac" />

***
**A single table backup was taken using the expdp utility by using the TABLES parameter, which exports only the required table into a dump file along with a log file for verification.**

<img width="890" height="493" alt="image" src="https://github.com/user-attachments/assets/357d91cf-99d6-46e7-80ab-921a83454cab" />

***
**After switching to the first terminal, the backup directory /u01/oraclebackup/ is properly configured and contains successful Oracle Data Pump exports, including full database, schema-level, and table-level backups. Each export has its corresponding .dmp file (data backup) and .log file (execution details), confirming that all backup jobs were completed successfully with proper logging.**

<img width="898" height="165" alt="image" src="https://github.com/user-attachments/assets/f7efea87-9744-4704-baf0-c09a71907d7a" />

***
**The USERS tablespace was successfully exported using Oracle Data Pump. Both dump and log files were created in the specified directory, confirming a successful and complete backup operation.**

<img width="885" height="488" alt="image" src="https://github.com/user-attachments/assets/f8103b9f-5f0c-4eef-8643-3e63dc447983" />

***
**After switching to the first terminal,the Oracle Data Pump backup directory is properly configured and contains successful full, schema, table, and tablespace-level exports with corresponding log files, confirming proper backup management.**

<img width="876" height="201" alt="image" src="https://github.com/user-attachments/assets/94221e54-7f12-4db7-b2a8-a948d2d20acb" />

***
**The HR.EMPLOYEES table was successfully exported using Oracle Data Pump with a query filter. The corrected syntax ensured proper execution and accurate extraction of only the required records, confirming a successful conditional backup.**

<img width="890" height="499" alt="image" src="https://github.com/user-attachments/assets/b4a9c2a0-616c-4d67-aba0-b71eba19d13d" />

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
