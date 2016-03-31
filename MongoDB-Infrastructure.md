This document outlines some technical details about how the Modulus MongoDB offering works.

# SHARED DATABASE

Every MongoDB database exists within the Modulus MongoDB cluster. Authentication is done using MongoDB's built-in users and authentication mechanisms.

# RELIABILITY

Data should be backed up manually using the export functionality in your database dashboard or by using the mongoexport or mongodump command line tools directly. Check your database dashboard for connection information.
 