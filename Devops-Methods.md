## Class Databaseutil

### Getconnection()

Creates Jdbc Connection.

### Closeconnection(Connection Connection)

Closes Jdbc Connection.

***

## Class Appproperties

### Loadproperties()
Loads Properties File From Classpath.

***

## Class P3producer

### Send(String Topic, List<string> Msgs)
Initializes And Processes Producer Records.

### Close()
Closes Producer Connection.

***

## Class Inputfilereader

### Execute(String Inputfilepath, String Outputfilepath, Int Linelimit, Int Seconds)
Reads The File Into JSON Parser

### Readfile()
Reads CSV And Writes To Kafka

### Processnextline()
Processes The Next Line Of The CSV.

***

## Class Parser

### Read(Int N)
Writes CSV Into A JSON Object

### Close()
Closes File Reader