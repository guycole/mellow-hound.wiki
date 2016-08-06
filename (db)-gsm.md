* One row for each observation of a GSM station

Column | Data Type | Key | Note
-------|-----------|-----|-----
id | bigint | PK | primary row key, autoincrement
observation_id | bigint | FK | join w/observation
register_flag | boolean || true, registered w/mobile network
base_station_id | int || base station id
arfcn | int || absolute RF channel number
bsic | ibt || base station identity
cid | int || cell identity
lac | int || location area code
mcc | int || mobile country code
mnc | int || mobile network code
psc | int || psc
asu_level | int || signal level
dbm | int || signal strength in dBm
level | int || signal strength
