* raw data load history

Column | Data Type | Key | Note
-------|-----------|-----|-----
id | bigint | PK | primary row key, autoincrement
installation_id | bigint || join w/installation
observation_id | bigint || join w/observation
time_stamp | timestamp || xx
file_name | vc || AWS S3 file name