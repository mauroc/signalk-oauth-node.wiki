when making API calls that require a vessel id, the following values are allowed

* self or SELF (literal)
* imo:mmsi:{9 digit MMSI} - Example: imo:mmsi:263837273 
* imo:mmsi:{Partial MMSI} - Example: imo:mmsi:347*. Note: not all endpoints support this.
* squiddio:vesselID:<squiddio ID>. Example: squiddio:vesselID:28375. Use this if your boat doesn't have a MMSI. To obtain your boat's squiddio ID, log into squiddio -> Dashboard -> click on your boat's link. The ID is the number that appears after the word 'boats' in the URL
