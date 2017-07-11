General instructions for the use of the application. If you want a more general introduction to R use the [Quick R website](http://www.statmethods.net). For additional analysis or visualization in R contact Mitch Gritts.

It takes a while to load the data, please be patient.

## Setup

Install the latest versions of [R](https://cran.r-project.org/) and R Studio.

Install the following packages in R. (Copy and paste the command below)

## Preview Tab

The application opens to input fields, a map, and table of collared animals. The map and table display the data selected in the filter section. The map defaults to CBHS. Currently, only MULD can be filtered by Management Area. The data can be filtered by NDOWID click the field and select the ID from the list (or type the number then press enter). If you want to filter by date range I recommend entering the beginning and end date first, then check the Use Date Range button.

The map is interactive. Click on the points to get a popup with the NDOW ID of that animal. Each color is a different animal. The paths on this page only show one point per day.

Any field in the table can be searched using the search bar on the right. The table can be sorted by clicking the arrows next to each column name.

After You've selected the data you want to see in more detail click the Use Data button, this will take you to the Spatial tab. (When the button is clicked the movement parameters are calculated, and every GPS point of the selected animals are displayed. This may take some time depending on how many animals you have selected.)

## Spatial Tab

To estimate a home range select the method and enter the contour levels to estimate (multiple values should be separated by a comma: 25, 50, 75). Then click update map. 

## Movement Tab

This tab can be used to plot several parameters related to animal movement. Once you've selected the figure you want to display click create graph. At the bottom is an interactive graph of the Net Squared Displacement. This is useful for pinpointing migration start and end dates. Refer to [Bunnefeld et al. 2010](http://onlinelibrary.wiley.com/doi/10.1111/j.1365-2656.2010.01776.x/full) for more information on NSD calculations and utility.

## Data Tab

The fourth page shows all the GPS data for individuals displayed on the map. This includes every GPS fix (not only every 20 as mapped) for the species, management area (for deer), NDOW ID, and date range selected. This data can be downloaded as a .CSV file by clicking the *Download Data* button, and saved to your Downloads folder. The downloaded data will include every GPS location.

## About the Data

The data source is hard-coded into the application. Future development may allow for selection of your data sources. To overcome this limitation, fork and clone this repo to your hard drive and modify as needed.

The sources of raw data are the GPS collar manufacturers for each collar. This data is organized and maintained in a relational database by NDOW GIS & Game staff. New collar data is migrated to the database once a month. Therefore, the data in this application isn't the most up to date. At the greatest, the data is delayed by 30 days. The data is stored on NDOW's network, therefore users must be networked to and have permission for the Game folder on the GIS Share drive. This is due to the sensitive nature of location data. This is a temporary solution, we are looking for alternatives that will make the data more accessible to all staff that may use this data.