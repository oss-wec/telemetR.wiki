## About the Data

The data source is hard-coded into the application. Future development may allow for selection of your data sources. To overcome this limitation, fork and clone this repo to your hard drive and modify as needed.

The sources of raw data are the GPS collar manufacturers for each collar. This data is organized and maintained in a relational database by NDOW. New collar data is migrated to the database once a month. Therefore, the data in this application isn't the most up to date. At the greatest, the data is delayed by 30 days. The data is stored on NDOW's network, therefore users must be networked to and have permission for the Game folder on the GIS Share drive. This is due to the sensitive nature of location data. This is a temporary solution, we are looking for alternatives that will make the data more accessible to all staff that may use this data.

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