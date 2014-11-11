This module is used to interface between different systems and BLIS. Currently a Sanitas implementation exists. 

## How to use
1. Due to the reliance of an implementation, the specific interfacers must have methods `retrieve()`, `process()` and `send()` 
 

#### retrieve( )

* To In the case of Sanitas retrieving works behind the scenes, data will be retrieved automatically.

* For medboss, the interfacer must listen for when a user searches for a specific number or name, a call to `interfacer::retrieve()` will then handle going to the mssql db and retrieving the specific details. 


#### send( )
* In both case sending the result is as simple as calling Interfacer::send(testId).

For more technical details see #79 #87 #94 for more details, and check in the app/api/ folder.