## Roadmap
  * receive push messages (notices)
  * optionally use g+ identity
  * 2 app keep-alive
  * config: section [Messages]
    * connection lost/gain 
    * cell data service in/out 
    * wifi service in/out
  * sync lists (of fences, friends, etc)
  * config dump
  * Homescreen Widget User X status
  * accelerometer un-idle detection, phone wake un-idle detection
  * auth key update

## Update (March 2015)
  * selectable message generation (location updates; everything else)
  * http push, grpc
  * Activity log ui animation/reimagining

## Rebuild (September 2014)
  * WebSocket SSL
  * larger variety of messages sent to server
    * config change
    * wifi scan
    * app background start / stop

## Rebuild (April 2014)

### Screens
  * Activity Log
    * [date/age] [activity] [synced w/ server]
  * Map
    * OpenStreetMap
  * Friends
    * Add friend
    * Alert the next time this friend leaves or settles at a location
  * Settings
    * Reporting Frequency (every [15,10,5,3,2,1] minutes)
    * Logged in as username
    * Start on boot Y/N
    * Stop reporting when battery is below (15%)
    * Advanced
      * api url (wss://)
    * Sensors
      * Use GPS
      * Use Android Cell tower location
      * Use Android wifi location
      * Use 3rd party wifi location (geomena, mozilla locations)
  * Homescreen Widget On/Off

