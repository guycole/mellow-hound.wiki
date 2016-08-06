* Bluetooth Low Energy (BLE) beacon observation

Column | Data Type | Key | Note
-------|-----------|-----|-----
id | bigint | PK | primary row key, autoincrement
observation_id | bigint | FK | join w/observation
address | varchar(48) || hardware address
name | varchar(48) || friendly name
rssi | int || signal strength
raw_scan | varchar(128) || raw advertising payload as hex bytes