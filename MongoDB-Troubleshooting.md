Many customers run into problems when it comes to connecting to their mongodb, or connecting their mongodb to their app.  This guide will help with common issues that customers run into.

### 1. MONGO AUTH ERROR

The mongo auth error commonly occurs when a user tries to connect to their mongodb through the command line interface and their drivers are out of date.  Our newest shared mongodb plans run on 3.x.x instances, and this requires having the latest mongodb drivers to connect to.  

The latest mongo drivers can be downloaded here: `Mongo drivers`

### 2. MODULUS MONGO WILL NOT CONNECT TO ROBOMONGO

Only Robomongo 0.9.0 RC4 is compatible with 3.x.x instances of mongodb.  Robomongo can be downloaded here: `Robomongo Download`
Instructions on connecting Robomongo to your database can be found here: 
`Robomongo with Modulus Instructions`

 Other alternatives to Robmongo include: `HumongouS.io` and `MongoChef.`

### 3. CANNOT LIST INDEXES

This issue occurs on our shared mongodb plans because it is a restricted command.  'list collections' should be used instead.  

### 4. OPLOG TAILING FOR METEOR

Oplog tailing is not available on our shared instances of mongodb.  A dedicated mongodb is needed for this.
Pricing for our dedicated mongo instances can be found here:  Dedicated Mongo Pricing

##### Note: dedicated mongos with replica sets are recommended for any production app.