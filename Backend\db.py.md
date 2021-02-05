# DB.py

This is the main database file. It controls all database queries required throughout the operation of the backend.

## AddLiveShow
### Method: innit

- Paramater show_info - Contains all info required for adding a new show to the database including:
  - Name
  - Channel Name
  - Duration
  - episodeNo
  - seriesNo
  - initialEvtid
  - initialEpPassed

The majority of this information is fetched from the TV Guide API either through the UI when the user search and selects basic show information, or afterwards when the API requests further information. This is all managed within Endpoints\endpoint_control and will be split out as part of this revamp.

This method then carries out setup activities:

- Connect to the database
- Create a database Cursor

Note: The show info being required in the innit method for this class ensures the class is initialised each time with a new database connection and cursor, one which is then closed once the new show is added to the database via the addToDB method

### Method: fetchChannelID

To save the new addition to the database, and avoid data duplication, this method will take the raw channel name (?) and convert it to the channel reference ID used within the database.

There will only ever be one channel to one show, hence the logic being once a match is found, return straight away.

The channel raw information is pulled through the class-defined variable of self.show_info using the JSON attribute "channel"

### Method: addtoDB

- Paramater - channelID
  - Do not use the channel ID supplied in the JSON, use the channelID we have fetched from the database

Insert the rest of the values using the appropriate JSON attribute. The database attributes are as follows:

- name
- channel
- duration
- episodeNo
- seriesNo
- initialEvtid
- initialEpPassed (This should be set to "N" manually)

Note: Database sanitisation is currently carried out via the UI i.e. duration via a selector etc. This is bad practice and I am aware, but for the time being, this needs to be taken into account

This method is the final method used within this instance of the class, with finishing statements of commit, and close. 

True is returned to signify a successful addition to the database. There is currently no error catching, but this will need to be implemented via a try/catch and returning false, with an error reason
