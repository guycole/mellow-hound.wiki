* Each observation platform (phone) has a row
* A physical phone might be listed multiple times (once for each installation)

Column | Data Type | Key | Note
-------|-----------|-----|-----
id | bigint | PK | primary row key, autoincrement
uuid | varchar(48) | UQ | unique installation identifier
phone_line | varchar(16) || associated line1 telephone number
platform | varchar(32) || android, iOS, etc
device | varchar(48) || galaxy note 4, etc
note | varchar(128) || free form note