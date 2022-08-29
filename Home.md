This application will offer the users to read bank transactions and figure out where you are spending your money.

/tags
POST -> create a new tag 

/tags?start=<startdate>&end=<enddate>
get for each tag the total amount transactions and percentage spent in that period 

/transactions
POST -> take the provided transactions, verify they do not exist and store them

/transactions/<UUID>/<TAGNAME>
PUT -> add tagname to transaction,

