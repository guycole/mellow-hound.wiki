* One row for each observation of a WCDMA station

Column | Data Type | Key | Note
-------|-----------|-----|-----
id | bigint | PK | primary row key, autoincrement
observation_id | bigint | FK | join w/observation
register_flag | boolean || true, registered w/mobile network
cid | int || cell identity
lac | int || location area code
mcc | int || mobile country code
mnc | int || mobile network code
psc | int || primary scrambling code
uarfcn | int || UMTS absolute RF channel number
asu_level | int || LTE signal level
dbm | int || signal strength in dBm
level | int || signal level