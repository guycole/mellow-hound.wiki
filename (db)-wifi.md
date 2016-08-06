* WiFi observation, one row for each observation of 802.11 access point

Column | Data Type | Key | Note
-------|-----------|-----|-----
id | bigint | PK | primary row key, autoincrement
observation_id | bigint | FK | join w/observation
frequency | int || center frequency
level | int || signal strength
ssid | varchar(128) || network name
bssid | varchar(128) || access point address
capability | varchar(128) || AP auth, key management, encryption 
passpoint_name | varchar(64) || passpoint operator name
passpoint_venue | varchar(64) || passpoint venue name