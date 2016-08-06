* raw data load history

Column | Data Type | Key | Note
-------|-----------|-----|-----
id | bigint | PK | primary row key, autoincrement
installation_id | bigint || join w/installation
observation_id | bigint || join w/observation
version | int || message version (from S3 metadata)
file_name | varchar(48) || AWS S3 file name
ble_pop | int || BLE beacon population
cell_cdma_pop | int || CDMA cell population
cell_gsm_pop | int || GSM cell population
cell_lte_pop | int || LTE cell population
cell_wcdma_pop | int || WCDMA cell population
wifi_pop | int || WiFi population

