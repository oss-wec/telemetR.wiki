The data for telemetR is currently pulling from two .csv files. We are in the process of migrating this data to a database. To run the demo there are no requirements other than the two .csv files.

## Using Your Data

If you want to use telemetR with your data it first needs to be converted to the following formats.

### Collar Data

This spreadsheet has all the telemetry data with animal IDs. Below is the metadata for each field.

| Field   |      Type      |  Description |
|----------|:-------------:|------|
| locid |  chr | A unique ID for each location. We use a concatenation of NDOW ID and Timestamp |
| ndowid |  int   |   A unique ID for each animal. We use integers for all our animals. I recommend using an integer |
| timestamp | POSIXct | A standard time format. I use the YYYY-MM-DD HH:MM:SS format as this easily converted |
| long_x | num | WGS 83 longitude of the location. It must be geographic coordinates, no UTMs |
| lat_y | num | WGS 83 latitude of the location |
| hdop | num | hdop reading from the fix |
| species | chr | We use a 4 digit alpha code to denote species. For example, MULD = mule deer |
| mgmtarea | int | An area ID assigned to each animal. This can be thought of as a study ID. For our purposes we are using statewide hunt units of where the animal was captured. This can be any integer, just be consistent |
| deviceid | chr | The serial number of the collar on the animal. |

### Animal Data

This data is used to populate the filters and tables. 

| Field   |      Type      |  Description |
|----------|:-------------:|------|
| ndowid |  int   |   A unique ID for each animal. We use integers for all our animals. I recommend using an integer |
| spid | chr | We use a 4 digit alpha code to denote species. For example, MULD = mule deer |
| gender | chr | sex of the animal |
| mgmtarea | int | An area ID assigned to each animal. This can be thought of as a study ID. For our purposes we are using statewide hunt units of where the animal was captured. This can be any integer, just be consistent |
| deviceid | chr | The serial number of the collar on the animal. |
| fate | chr | The ultimate fate of the animal or collar |
| fate_dt | date | The data that the fate occured |
| inservice_dt | date | The date the collar is deployed | 
| outservice_dt | date | The date the collar is removed from the animal |
| oldid | chr | Any ID for the animal that is a character. This can be helpful for referencing the integer IDs |

If you need any help formatting your data, let me know via an Issue or email.