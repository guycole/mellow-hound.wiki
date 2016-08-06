* One row for each observation of a LTE station

Column | Data Type | Key | Note
-------|-----------|-----|-----
id | bigint | PK | primary row key, autoincrement
observation_id | bigint | FK | join w/observation
register_flag | boolean || true, registered w/mobile network
ci | int || cell identity
earfcn | int || absolute RF channel number
mcc | int || mobile country code
mnc | int || mobile network code
pci | int || physical cell id
tac | int || tracking area code
asu_level | int || LTE signal level
dbm | int || signal strength in dBm
level | int || signal level
timing_advance | int || LTE timing advance
