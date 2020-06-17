## Class Init
### Startspark()
Initiates The Spark Session And Calls The Builder Method On The Consumer.

### Endspark()
Calls The Close Method On The Session

***

## Class Consumer
### Builder(Sparksession Spark)
Initializes Spark Streaming,  Defines Structs, Applies Structs To Dataset And Calls The Sparkoperations Method.

### Sparkoperations(Sparksession Spark, Dataset<row> Json)
Starts A Timer For Startup
Calls The Dataset Transformations
Calls The Method To Write Results To The Database.

***

## Class Createsparksession
### Createsession()
Creates The Spark Session

### Getsession()
Returns The Session.

***

## Class Datareader
### Parseheaders(Dataset<row> Datacsv)
Parses The Headers Of The Contents Of A Csv.

***

## Class Database
### Writetodatabase(Dataset<row> Datain, Int Whichtable)
Persist The Data To A Database With A Function Factory To Decide On The Table.

***

## Class Simpletransform
### Productionforcountyyearly()
Removes Nulls And Returns Water, Oil, And Gas Totals By County And Year.

### Locationyearly(Boolean Condition)
Parses Out The Locations Into Latitude, Longtitude, Town, State, County, Year, Gas, Water, Oil, Id Columns

### Allcompany()
Retuns All Distict Company Names

### Townvswell()
Returns Wells Per Town

### Countyvswell()
Returns Wells Per County
