* Geographic location of observation

Column | Data Type | Key | Note
-------|-----------|-----|-----
id | bigint | PK | primary row key, autoincrement
observation_id | bigint | FK | join w/observation
time_stamp | timestamp || fix time stamp
provider | varchar(32) || location provider, i.e. GPS
accuracy | double || estimated accuracy in meters
altitude | double || altitude in meters
latitude | double || latitude in degrees
longitude | double || longitude in degrees