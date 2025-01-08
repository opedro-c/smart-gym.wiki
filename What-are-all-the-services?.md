# Core Service
A huge crud of all entities. It must store the Gym, RFID, User and machines Data
* Gym basic data and ADMIN user credentials
* Users credentials and what users are enabled in that Gym, managed by ADMIN user
* RFID data and relationship between user and RFID
* Machines data and what is the "origin_id" of each machines

# Workout Logs Service
The listener of Machine Workout data. It connect to online MQTT Broker and receive Workout register by machine, with user_id and origin_id. This service does not relate and communicate with Core Service. It only store and save Machine data. And also provide a HTTP route to provide datas.
* Receive machine workout data via MQTT
* Provide HTTP GET routes to provide data to Frontend

# Status machine Service
It store the current status of all machines in gym. It does not have any database, it stores in memory. So it only connect to MQTT Broker and provide a basic websocket connection to broadcast these datas.
* Listen for updates about machines connection or disconnection via MQTT
* Provide a websocket to broadcast about of these datas.

# Machine Firmware
It the esp32, so it has a RFID sensor
* Listen for RFID sensor for a new card. If it get someone it calls the Core Service to get the user_id of that RFID (If the relation does not exist some red led or buffer active to notify user about it)
* With the user_id stored after last step, it wait for new workout sensor, if some sensor active it sends to online MQTT with "user_id" (from RFID) and "origin_id" (from machine configuration in SPIFS)
* When some Timeout is reached, it send to online MQTT a update about its current state.