* One row for each observation of a CDMA station

Column | Data Type | Key | Note
-------|-----------|-----|-----
id | bigint | PK | primary row key, autoincrement
observation_id | bigint | FK | join w/observation
register_flag | boolean || true, registered w/mobile network
base_station_id | int || base station id
latitude | int || encoded latitude
longitude | int || encoded longitude
network_id | int || network id
system_id | int || system id
asu_level | int || signal level
cdma_dbm | int || CDMA RSSI in dBm
cdma_ecio | int || CDMA Ec/Io
cdma_level | int || CDMA signal level
dbm | int || signal strength in dBm
evdo_dbm | int || EVDO RSSI in dBm
evdo_ecio | int || EVDO Ec/Io in db
evdo_level | int || signal level
evdo_snr | int || signal to noise
level | int || signal level
