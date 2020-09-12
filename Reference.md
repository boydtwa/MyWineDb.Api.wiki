<link rel="stylesheet" type="text/css" media="all"  href="https://stackpath.bootstrapcdn.com/bootstrap/4.4.1/css/bootstrap.min.css" integrity="sha384-Vkoo8x4CGsO3+Hhxv8T/Q5PaXtkKtu6ug5TOeNV6gBiFeWPGFN9MuhOf23Q9Ifjh" crossorigin="anonymous" />

# Reference for MyWineDb.Api #
## <a id="Top">Functions</a> ##
  <div class="alert alert-info">
    <strong>Info!</strong> Unless otherwise noted references to GUID values do not contain dashes
  </div>

- [Get Cellar Bottle Details](#GetCellarBottleDetails)
- [Get Cellars](#GetCellars)
- [Get Cellar Summary Bottles](#GetCellarSummaryBottles)
- [Get Inventory Report Html](#GetInventoryReportHtml) 
- [Get Bottle Tree](#GetBottleTree)


### <a id="GetCellarBottleDetails">Get Cellar Bottle Details</a> ###

| | |
| - | - |
| Description | Retrieves a Detail Bottle Record for provided Bottle Id |
| Uri | /api/GetCellarBottleDetails?code=\<function code\>  |
| Method | POST |


**Header:** None 


**Body:** 
```javascript
{"PartitionKey":"<email address of user>","RowKey":"<cellar GUID>-<wine bottle GUID>-<wine GUID>-<winery GUID>-<bottle GUID>"}
```
**Response:**
```javascript
{
    "EntityKeys": {
        "BottleId": {
            "PartitionKey": "<email address of user>",
            "RowKey": "<cellar GUID>-<winery GUID>-<wine GUID>-<wine bottle GUID>-<bottle GUID>",
            "TimeStamp": "<time stamp of record insert/update>"
        },
        "CellarId": {
            "PartitionKey": "<email address of user>",
            "RowKey": "<cellar GUID>",
            "TimeStamp": "<time stamp of record insert/update>"
        },
        "WineryId": {
            "PartitionKey": "<Country of Origin (e.g., USA)>",
            "RowKey": "<winery GUID>",
            "TimeStamp": "<time stamp of record insert/update>"
        },
        "WineId": {
            "PartitionKey": "<Country of Origin (e.g., USA)>",
            "RowKey": "<winery GUID>-<wine GUID",
            "TimeStamp": "<time stamp of record insert/update>"
        },
        "WineBottleId": {
            "PartitionKey": "<Country of Origin (e.g., USA)>",
            "RowKey": "<winery GUID>-<wine GUID>-<wine bottle GUID>",
            "TimeStamp": "<time stamp of record insert/update>"
        },
    },
    "BarCode": "<User Created Barcode on Bottle>",
    "CellarDate": "<Date Bottle was placed in Celler or Creation Date of Bottle Record>",
    "DrinkDate": "<will be null in Bottle table, Populated when Bottle is consumed and record is added to archive>",
    "PricePaid": <Price_Paid_by_User_for_Bottle_as_number>,
    "RetailPrice": <Winery_Retail_Price_for_Bottle_as_number>,
    "UPC": "<Universal Product Code on Bottle>",
    "Size": <Quantity_of_Wine_in_Bottle_measured_in_milileters_stored_as_integer>,
    "QuantityProduced": "<Number_of_bottles_produced_in_this_size_as_string>",
    "BottleNumber": "<Bottle_number_as_in_1_of_<QuanitityProcduced>_as string>",
    "WineName": "<Name of Wine>",
    "WineProductLine": "<Product Line of Wine (e.g., Reserve)>",
    "Color": "<Color of the Wine (e.g., RED, WHITE, (or Rose)>",
    "WineReleaseDate": <Date_Wine_Was_Release>,
    "WineVarietalType": "<Varietal Type of Wine (e.g., Merlot or Red Blend)>",
    "WineMaker": "<Name of the Wine Maker>",
    "WineAppellation": "<The Registered AVA where grapes originate>",
    "ResSugar": "<Residual Sugar of the wine as a percent formatted as a string>",
    "AlcPercent": "<Alcohol percentage of the wine formatted as a string>",
    "isDessert": <Boolean_indicating_if_wine_is_a_desert_wine>,
    "isRose": <Boolean_indicating_if_wine_is_a_rose>,
    "isEstate": <Bollean_indicating_if_wine_is_an_estate_wine>,
    "WineryName": "<Name of the Winery>",
    "WineryRegion": "<Region where winery is located (e.g., Washington (state))>",
    "WineryAddress": "<Address of the Winery>",
    "WineryGeoCoordinates": "<The Geographic Coordinates for the winery location>",
    "Vintage": <The_year_the_grapes_were_harvested_as_integer>,
    "VarietalDetails": [
        {
            "WineVarietalId": {
                "PartitionKey": "<The color of the grape>",
                "RowKey": "<winery GUID>-<wine GUID>-<varietal code (e.g., CABSAUV)>",
                "TimeStamp": "<Timestamp when record was created>"
            },
            "VarietalName": "<Name of Grape Varietal (e.g., Cabernet Savignon)>",
            "Percentage": "<Percentage of Varietal as string>",
            "VineyardDetail": {
                "VineyardVarietalId": {
                    "PartitionKey": "<The color of the grape>",
                    "RowKey": "<vineyard GUID>-<vineyard varietal GUID>",
                    "TimeStamp": "<Timestamp when record was created>"
                },
                "VineyardName": "<Name of Vineyard>",
                "Region": "<Region where vineyard is located (e.g., Washington (state))>",
                "VineyardAppellation": "<Registerd AVA where vineyard is located>",
                "Address": "<Address of the vineyard>",
                "PhoneNumber": "<phone number of the vineyard>",
                "Email": "<email address for vineyard>",
                "GeoCoordinates": "<<The Geographic Coordinates for the winery location>",
                "CloneName": "<Name of the clone for Varietal>",
                "VineyardPercentage": "<Percentage of grape from vineyard used in wine>",
                "Notes": ["<Placeholder for a collection of notes on vineyard varietial">]
            }
        }
    ],
    "Notes": ["<Placeholder for a collection of notes on the bottle>"]
}
```

[Go to Top of Page](#Top) | [Home](Home)

### <a id="GetCellars"> Get Cellars</a> ###

| | |
| - | - |
| Description | Get the list of cellars in the database |
| Uri | /api/GetCellars?code=\<function code\>  |
| Method | GET |


**Headers:** None 


**Body:** None 

**Response:**
```javascript
[
    {
        "CellarId": {
            "PartitionKey": "<email address of user>",
            "RowKey": "<single GUID no dashes>",
            "TimeStamp": "<timestamp of record creation>"
        },
        "Name": "<Name of Cellar>",
        "Description": "<Description of Cellar>",
        "Capacity": <Capacity of Cellar as integer>,
        "BottleCount": <Number_of_Bottles_in_Cellar_as_integer>,
        "Value": <Value_of_Bottles_in Cellar_as_number>,
        "Bottles": <A_collection_placeholder_for_a_list_of_bottle_summaries>,
        "BottlesWithDetails": <A_collection_placeholder_for_a_list of bottles_details>
    }
]
```

[Go to Top of Page](#Top) | [Home](Home)

### <a id="GetCellarSummaryBottles"> Get Cellars Summary Bottles</a> ###

| | |
| - | - |
| Description | Get the list of Bottle summaries in a cellar |
| Uri | /api/GetCellarSummaryBottles?code=\<function code\>  |
| Method | POST |


**Headers:** None 


**Body:** None 
```javascript
{"PartitionKey":"<email of user>","RowKey":"<cellar GUID"}
```

**Response:**
```javascript
[
    {
        "BottleId": {
            "PartitionKey": "<email address of user>",
            "RowKey": "<cellar GUID>-<winery GUID>-<wine GUID>-<wine bottle GUID>-<bottle GUID>",
            "TimeStamp": "<time stamp of record insert/update>"
        },
        "CountryOfOrigin": "<Country of Origin (e.g., USA)>",
        "Region": "<Region where winery is located (e.g., Washington (state))>",
        "WineryName": "<Name of the Winery>",
        "WineName": "<Name of Wine>",
        "ProductLine": "<Product Line of Wine (e.g., Reserve)>",
        "Color": "<Color of the Wine (e.g., RED, WHITE, (or Rose)>",
        "Vintage": <The_year_the_grapes_were_harvested_as_integer>,
        "VarietalType": "<Varietal Type of Wine (e.g., Merlot or Red Blend)>",
        "Size": <Quantity_of_Wine_in_Bottle_measured_in_milileters_stored_as_integer>,
        "RetailPrice": <Winery_Retail_Price_for_Bottle_as_number>,
        "PricePaid": <Price_Paid_by_User_for_Bottle_as_number>,
        "BarCode": "<User Created Barcode on Bottle>",
        "IsDesert": <Boolean_indicating_if_wine_is_a_desert_wine>
    }
]
```

[Go to Top of Page](#Top) | [Home](Home)

### <a id="GetInventoryReportHtml">Get Inventory Report Html</a> ###

| | |
| - | - |
| Description | Get HTML based Inventory report |
| Uri | /api/GetInventoryReportHtml?code=\<function code\>  |
| Method | GET |


**Headers:** None 


**Body:** None 

**Response:**

See Function Code (GetInventoryReport.cs) and the ReportPieces.cs class to see how the report is constructed.

[Go to Top of Page](#Top) | [Home](Home)

### <a id="GetBottleTree">Get Bottle Tree</a> ###

| | |
| - | - |
| Description | Gets a Hierarchical Tree for displaying Wine HTML based Inventory report |
| Uri | /api/GetBottleTree?code=\<function code\>  |
| Method | GET |


**Headers:** None 


**Body:**
```javascript
{"PartitionKey":"<email of user>","RowKey":"<cellar GUID"}
```
**Response:**

```javascript
[
    {
        "Title": "<Vintage Year>",
        "Count": "<Count of Bottles in Vintage as Integer>",
        "IsParent": "<bool always true for Vintage Years>",
        "ChildNodes": [
            {
                "Title": "<Wine Color>",
                "IsParent":"<bool always true for Wine Color>",
                "Count": "<Count of Bottles in Wine Color as Integer>",
                "ChildNodes": [
                    {
                        "Title": "<Wine Type>",
                        "IsParent": "<bool always true for Wine Type>",
                        "Count": "<Count of Bottles in Wine Type as Integer>",
                        "ChildNodes": [
                            {
                                "Title": "<Country-Region>",
                                "IsParent": "<bool always true for Country-Region>",
                                "Count": "<Count of Bottles in Country-Region as Integer>",
                                "ChildNodes": [
                                    {
                                        "Title": "<Winery>",
                                        "Count": "<Count of Bottles in Winery as Integer>",
                                        "IsParent": "<bool always true for Winery>",
                                        "ChildNodes": [
                                            {
                                                "Title": "<Name of Wine>",
                                                "IsParent": "<bool always true for Name of Wine>",
                                                "Count": "<Count of Bottles in Wine Color as Integer>",
                                                "ChildNodes": [
                                                    {
                                                        "Title": "<Bar Code For Wine>",
                                                        "IsParent": "<bool always false for Bar Code for Wine>",
                                                        "Count": 1,
                                                        "WineBottleId": {
                                                            "PartitionKey": "<email address>",
                                                            "RowKey": "<Cellar GUID>-<Winery GUID>-<Wine GUID>-<WineBottle GUID>-<Bottle GUID>",
                                                            "TimeStamp": "<Timestamp of Insert/Update>"
                                                        }}]}]}]}]}]}]},
    {
        "Title": "<Vintage Year>",
        ...
    }
]
```

[Go to Top of Page](#Top) | [Home](Home)


