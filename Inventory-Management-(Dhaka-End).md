# Purpose 
### Who is it for ?
For getting a overview of Modern Trade Client Type Items Stocks in one place . here Modern Trades All Products Ordered , Delivered , Gotten Requisition etc was calculated on time once any changes happens to stock of Modern Trade. 

# Pre Requisites 

* Must have at least one Modern Trade client type in the system.
* Modern Trade must have Product enlisted in the system.
* Modern Trade items have to provide requisition from Dhaka end.
 

# Features 

* Opening Stock	for all products under client 
* Received Quantity Calculated .
* Pending Delivery / Queue calculated on change of any stock.
* Delivered Items and stock calculated on change of stock .
* Closing Stock calculated on change of stock. 


# Route End Points 

| Endpoint |HTTP Method | Method |  Parameter| Description| 
|---|--- | --- | --- | --|
| `admin/inventory/stock`|`GET `|`	App\Http\Controllers\InventoryManagementController@index` | |  |
 

# Collaboration Diagram 

