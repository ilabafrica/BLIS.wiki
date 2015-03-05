# Introduction
The inventory module deal with the laboratory commodities from when they are received from suppliers to issuing to different locations within the hospital as well as stock taking (capturing the physical count) of the laboratory commodities.
In order to have a standard naming for commodities, units of issue and suppliers, There are three interfaces which include commodities, metrics and suppliers respectively where the name and descriptions are captured.

Commodities are the drugs, reagents and equipments required in the laboratory.

Metrics or unit of issue is the unit or quantity in which commodities or items are procured, stored, and and issued. For example in kilograms, milligrams(100mg) etc.
Suppliers are the companies or organizations that supply the laboratory with commodities.

## Components
The module consists of three components
Laboratory Stock Card,
Laboratory Top-Up Form and 
Laboratory Stock Take.


### Laboratory Stock Card
This component deals with receipts and issues. 
Receipts are the laboratory commodities that the hospital receives from suppliers.
Issues are the laboratory commodities that are given out to various points within the hospital. A user cannot issue a commodity that has not yet been received or whose quantity is 0.
The quantity received and quantity issued is critical in determining the stock balance.

### Laboratory Top-Up Form 
This component deals with making request for more commodities to be supplied to the laboratory. It consists of the commodities, how much of each is available, how much had been issued and how much is required(order quantity).

### Laboratory Stock Take
This component deals with taking a physical count of the commodities available at the laboratory and comparing it with the quantity remaining (stock balance) in the system. Stock taking can be done on a monthly and quarterly basis. Any discrepancies are captured as well as the total price of the commodities physically counted.