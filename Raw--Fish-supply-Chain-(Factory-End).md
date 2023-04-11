# purpose 
In Dhaka End we sell product and to sell the product we have to first stock items under a client so that the process continue fluently . 
But when Dhaka End going to fill up the empty stock or wants to increase the stock quantity then Dhaka End will go for Requisition for those client . Requisition quantity will deducted from factory end . It should have to keep ready for Dhaka end that's why Factory End keeps processing the required items using the factory end processing unit for Dhaka End Demand . 

Whenever Dhaka End Required items for requisitions given to client , their main Item source to provide is from Factory End. After completion of the full process and grading system item will be stock to cold storage and also other storage . Once the requisitions confirmed the items stock deduction from bulk storage will be there and will show the details with remaining stock quantity.

# Features 

### Requisition management 
* Can Add Requisitions with multiple items on different grade .
* A Drafts for filtering created Requisitions 
> as soon as requisition's will be created it will directly go to processing requisitions list
> it will go to Drafts to validate the Requisitions . If any change needed admin will able to 
> change the requisitions data or edit the product . 
* Can Add the new Items to the requisitions after creation of the requisitions.
* can Edit both Individual items quantity and full Requisition's too.
* Can add suppliers to the requisition items .
* can manage Requisition with multiple status and have a tab option to manage the status .
* A requisition can't enter for final requisition list without confirming the requisitions.
> have a separate list for watching the pending requisitions list .
* Can Approved , Reject , Return the requisitions .
* for reject , Return we store the customer remark for this decisions and we show it to admin in separate list .
* can send to unload from requisition's list . 

### Gate Man 
* can able to check in the raw item with Vehicle Number , Challan No , Remark.  
* can able to unload the order using barcode scanner . 
* from gate man unload , can able to provide dead and alive quantity for items .

### Chill Room 
* Transfer Stock To Processing Unit
> here user can also able to select Processing Type and  Processing Variant and also Production Quantity with alive , dead both type .
* can watch the stock details , Return Stock , Total Stock .

### processing unit 
* can manage Processing type wise Product with its variance .
> can able to manage the Variance of the type easily .
#### IQF processing 
* can measure soaking weight .
* can measure glazing weight with loss percentage and gain percentage .
* can measure return and wastage weight .

### block processing 
* can blocking with grades .
* can block counter .
* can calculate Excess volume.
* can also calculate return and wastage .

### Store In 
* on the time of move to store one can grade a product with multiple grading with different quantity of given amount.
* can transfer items quantity to Cold Storage .

### Cold Storage 
* can create multiple storage for product stock .
* can transfer amount from bulk storage to other storage.
* can watch a report of product damage amount , transfer amount , Reprocessed amount , closing stock data live.
* can reprocessed the specific amount , can calculate and keep track of damage quantity.



# Pre Requisites 

* Supply Item  
> from production managements, need to add supply item .
* Suppliers
> from production Management need to add suppliers to list.
* Grade Size 
> need to add Grade Size from configuration in production management.
* Block List 
> Need to add Block list from configuration in Production management .
* Size List 
> Need to add Size list for Block grade from Configuration in Production management.
* Need to Know for Processing item in Processing Unit.
> iqf_variant as  ['iqf', 'raw_iqf_shrimp', 'blanched_iqf_shrimp', 'cooked_iqf_shrimp']

> block_variant as ['block_frozen', 'raw_bf_shrimp', 'semi_iqf'];


# Route Endpoint's


### Requisitions and supply with Unload Supply 

| Endpoint |HTTP Method | Method |  Parameter| Description| 
|---|--- | --- | --- | --|
| ` admin/production-requisition/create`|`GET `|`App\Http\Controllers\ProductionRequisitionController@create` | |  |
|  `admin/production-requisition`  | `POST` | `App\Http\Controllers\ProductionRequisitionController@store` |  |  | 
|`admin/production-requisition/{production_requisition} `| `GET`|  ` App\Http\Controllers\ProductionRequisitionController@show` |   | |  
|`admin/production-requisition/{production_requisition}/edit`| `GET`| `App\Http\Controllers\ProductionRequisitionController@edit` |  |  | 
|`admin/production-requisition/{production_requisition}`| `PUT PATCH`| `App\Http\Controllers\ProductionRequisitionController@update` | `id ` |  | 
|`admin/production-requisition/{production_requisition}`| ` DELETE		`| `App\Http\Controllers\ProductionRequisitionController@destroy` | `id ` |  | 
|` admin/production-requisition-item/{id}`| ` POST	`| `App\Http\Controllers\ProductionRequisitionController@getRequisitionItems` | `id ` |  | 
|`admin/production-requisition`| `GET `| `App\Http\Controllers\ProductionRequisitionController@index` | `id ` | | 
|`admin/supply/items/add-products`| ` POST`| `App\Http\Controllers\ProductionSupplyListController@supply_items` | `id ` |  | 
|`admin/production-supply`| `GET `| `App\Http\Controllers\ProductionSupplyListController@index` | `id ` |   | 
|`admin/production-supply  `| `POST `| ` App\Http\Controllers\ProductionSupplyListController@store` | `id ` |  | 
|`admin/production-supply/{production_supply} `| `GET `| ` App\Http\Controllers\ProductionSupplyListController@show` | `id ` || 
|` admin/production-supply/{production_supply}/edit`| `GET `| ` App\Http\Controllers\ProductionSupplyListController@edit` | `id ` | | 
|`admin/production-supply/{production_supply}`| `PUT PATCH `| ` App\Http\Controllers\ProductionSupplyListController@update` | `id ` |  | 
|` admin/production-supply/{production_supply}`| `DELETE	 `| `App\Http\Controllers\ProductionSupplyListController@destroy` | `id ` | | 
| ` admin/production/unload/gate_man/raw_item`|`GET `|`App\Http\Controllers\ProductionUnloadController@gateman_raw_item` | |  |
| ` admin/production-unload`|`GET `|`App\Http\Controllers\ProductionUnloadController@index` | |  |



### IQF  / Block Processing 

| Endpoint |HTTP Method | Method |  Parameter| Description| 
|---|--- | --- | --- | --|
| `admin/production/processing-unit/iqf`|`GET `|`App\Http\Controllers\Production\ProductionIqfController@index` | |  |
| `admin/production/processing-unit/raw_iqf_shrimp`|`GET `|`App\Http\Controllers\Production\ProductionIqfController@raw_iqf_shrimp_index` | |  |
| `admin/production/processing-unit/cooked_iqf_shrimp`|`GET `|`App\Http\Controllers\Production\ProductionIqfController@cooked_iqf_shrimp_index` | |  |
| `admin/production/processing-unit/blanched_iqf_shrimp`|`GET `|`App\Http\Controllers\Production\ProductionIqfController@blanched_iqf_shrimp_index` | |  |
| `admin/production/processing-unit/iqf/data_pass`|`GET `|`App\Http\Controllers\Production\ProductionIqfController@data_pass` | |  |
| `admin/production/processing-unit/processing`|`POST `|`App\Http\Controllers\Production\ProductionIqfController@processing` | |  |
| `admin/production/processing-unit/fillet_processing `|`POST `|`App\Http\Controllers\Production\ProductionIqfController@fillet_processing` | |  |
| `admin/production/processing-unit/fillet_soaking `|`POST `|`App\Http\Controllers\Production\ProductionIqfController@fillet_soaking` | |  |
| `admin/production/processing-unit/fillet_glazing `|`POST `|` App\Http\Controllers\Production\ProductionIqfController@fillet_glazing` | |  |
| `admin/production/processing-unit/processing_to_clean	`|`POST `|` App\Http\Controllers\Production\ProductionIqfController@processing_to_clean` | |  |
| `admin/production/processing-unit/cleaning_to_grading `|`POST `|`  App\Http\Controllers\Production\ProductionIqfController@cleaning_to_grading` | |  |
| `admin/production/processing-unit/cleaning_to_glazing `|`POST `|`App\Http\Controllers\Production\ProductionIqfController@cleaning_to_glazing` | |  |
| `admin/production/processing-unit/processing_to_glazing`|`POST `|`  App\Http\Controllers\Production\ProductionIqfController@processing_to_glazing` | |  |
| `admin/production/processing-unit/processing_to_soaking`|`POST `|`App\Http\Controllers\Production\ProductionIqfController@processing_to_soaking` | |  |
| `admin/production/processing-unit/soaking_to_glazing`|`POST `|`App\Http\Controllers\Production\ProductionIqfController@soaking_to_glazing` | |  |
| `admin/production/processing-unit/glazing_to_randw`|`POST `|`App\Http\Controllers\Production\ProductionIqfController@glazing_to_randw` | |  |
| `admin/production/processing-unit/grading	`|`POST `|`App\Http\Controllers\Production\ProductionIqfController@grading` | |  |
| `admin/production/processing-unit/grading_to_glazing`|`POST `|`App\Http\Controllers\Production\ProductionIqfController@grading_to_glazing` | |  |
| `admin/production/processing-unit/soaking`|`POST `|`App\Http\Controllers\Production\ProductionIqfController@soaking` | |  |
| `admin/production/processing-unit/glazing`|`POST `|`App\Http\Controllers\Production\ProductionIqfController@glazing	` | |  |
| `admin/production/processing-unit/randw`|`POST `|`App\Http\Controllers\Production\ProductionIqfController@randw` | |  |
| `admin/production/processing-unit/soaking/data_pass	`|`POST `|`App\Http\Controllers\Production\ProductionIqfController@soaking_data_passg` | |  |
| `admin/production/processing-unit/glazing/data_pass`|`POST `|`App\Http\Controllers\Production\ProductionIqfController@glazing_data_pass` | |  |
| `admin/production/processing-unit/randw/data_pass`|`POST `|`App\Http\Controllers\Production\ProductionIqfController@randw_data_pass` | |  |


### inventory 
| Endpoint |HTTP Method | Method |  Parameter| Description| 
|---|--- | --- | --- | --|
| `admin/inventory/move_to_store`|`POST `|`App\Http\Controllers\Inventory\InventoryStoreInController@move_to_store` | |  |
| `admin/inventory/store-in`|`GET `|`App\Http\Controllers\Inventory\InventoryStoreInController@store_in` | |  |
| `admin/inventory/cold_storage/bulk_storage_datapass`|`POST `|`App\Http\Controllers\Inventory\InventoryStoreInController@bulk_storage_datapass`| |  |
| `admin/inventory/cold_storage/bulk_storage`|`GET `|`App\Http\Controllers\Inventory\InventoryStoreInController@bulk_storage` | |  |

# Sequential and Process Diagram

* Step 0 (Initial) : 

![Raw  Fish supply Chain_page-0001](https://user-images.githubusercontent.com/51045712/230833058-7171baae-8964-4110-8f47-4fa146a4a6ce.jpg)

* Step 1 , Type 1 : 
 
![Processing IQF_page-0001](https://user-images.githubusercontent.com/51045712/230833077-c7abdc8a-1e79-49af-9dcb-27f3b915ece0.jpg)

* step 1 , Type 2 : 

![Block Frozen Processing_page-0001](https://user-images.githubusercontent.com/51045712/230833087-2a81683e-0bf2-4c92-85ca-764d5b76edcc.jpg)

#  Collaboration Diagram 

