you have several options
* manually: 
  * log into squiddio and go to http://squidd.io/positions/new. The browser will attempt to determine your current coordinates (or you will have to enter them manually)

  * if your don't care about the position being the correct one, and just want to test some of the API calls that require a known vessel location, you can select the "POST navigation info to sQuidd.io " option in the Signalk Oauth server main menu. This creates a POST with some standard "demo" coordinates (somewhere in the San Francisco bay). 


* automatically: 
  * in Signalk Oauth: set the updInterval option in the oauth-settings.json file to any value greater than 10. This waits for the first GLL sentence and then POSTs the GPS position to sQuiddio, then waits another {updInterval} seconds. POSTs also include the latest value of any other Signalk vessel.* parameter (e.g. navigation.courseOverGround) received during the interval. 

  * using SpotTracker, or the OpenCPN plugin, geosms etc. See more at http://squidd.io/faq#follow



