# Purpose 

### what Requisition does in ERP ?
it's way to provide Modern Trade(Party Type) Items so that They can sell those item to their online and inhouse client . When A Requisition will successfully placed after the process completions the given Items quantity will be added to Modern Trade Inventory Product Stock . When Modern Trade lack any product they need in market to sell they will get the requisition with requested quantity .

### Process Name of a Requisition 
1. Requisition creation ( On select Modern Trade and provide quantity to that Items)
2. Partition the Requisition into different quantity and we call it DO creation .
3. Partial Requisition(Delivery Order-> DO) goes to Dispatch Requisition .
4. Dispatch Requisition ( where they will finally Provide the Quantity to Partial Requisition or Delivery Order or DO )
5. Unload Requisition ( Confirmed and quantity provided DO will waiting in Unload Requisition , here Gate Man will Unload the Requisition and confirm the Quantity , If he receive little or much it will count as Imperfect DO . )

### what is Imperfect Requisition 
On Unloading the Requisition (DO -> partially created Requisition ) if gateman received quantity is not as same as the provided quantity from Dhaka End on the phase of Dispatch Requisition . it will counted as Imperfect Requisition . Imperfect can be more than Provided Quantity or it can be less than Provided Quantity . 

### what is DO ?
DO means Delivery Requisitions . As Modern Trade Items Demand some time factory have to release the items that he have on hand partially to keep the sell on. For this problem , Requisition can be divided into multiple portion until full requested quantity will not be given to Modern Trade (Party ) . And The on delivery time we delivered the requisition partially. 


# Features 

* Add Requisition for multiple product at the same time.
* Can edit Items Quantity .
* can edit full Requisitions Data. 
* can detach item from requisitions .
* Can delete requisitions .
* can print requisitions
* can get all recent requisitions at one place .
* can get imperfect requisitions at one place .
* can create Delivery Order  for partially deliver requisition
> as a example on creation time , we keep 100kg for one items. now we want to partially deliver only 50kg quantity items on this recurring 
requisitions .he can do it easily from do page . if he wants to deliver it in 3 parts with giving 30kg on a delivery .

* Upload pdf to system for requisitions and download to computer.
* can  dispatch order watching stock availability and up to date with stock quantity available in bulk stock .
* On the unloading time from Dhaka end , if dhaka end received more quantity or less quantity than provided quantity then , we manage it by 
Imperfect Requisition with having a remark for this imperfect and a sample or a pdf or png or we can say a file as a proof of this imperfect requisitions. 
* Barcode for scan from dhaka end unload .


# Pre Requisites

1. Product Creation 
> from product management add product to system .
2. Client Create( Only Modern Trade)
> need to create client from Client Management with type Modern Trade .
3. Attach Product with Client 
> from client management in Client list you can attach the product with client and that's it now your client and product are attached .
### Optional 
>  good to have bank account or if Bikash , Rocket or Nogod account as your convenience.


 # Route Endpoints

 
| Endpoint |HTTP Method | Method |  Parameter| Description| 
|---|--- | --- | --- | --|
| `admin/requisition/confirm/{id}`|`GET`|`App\Http\Controllers\RequisitionController@confirm ` | `id `|  |
|  `admin/requisition/status`  | `GET` | `App\Http\Controllers\RequisitionController@confirm` |    `id` |  | 
|` admin/requisition/party-warehouses	 `| `POST`|  `App\Http\Controllers\RequisitionController@party_warehouses` |   | |  
|`admin/requisition/view-print/{id}	`| `GET`| `App\Http\Controllers\RequisitionController@requisitionPrint	` |  |   | 
|`admin/requisition/delivery-confirm/data`| `POST`| `App\Http\Controllers\RequisitionController@deliveryConfirm` | `id ` |   | 
|`admin/requisition/resolve-delivery-confirm/data`| ` POST`| `App\Http\Controllers\RequisitionController@resolveDeliveryConfirm	` | `id ` |  | 
|` admin/requisition/delivery-return	`| ` POST`| `App\Http\Controllers\RequisitionController@return	` | `id ` |  | 
|`admin/requisition/confirm/Imperfection`| `POST `| `App\Http\Controllers\RequisitionController@confirmImperfection` | `id ` |  | 
|`admin/requisition/cancel/Imperfection	`| ` POST`| `App\Http\Controllers\RequisitionController@cancelImperfection` | `id ` |  | 
|` admin/requisition/barcode/scan `| `GET`| `App\Http\Controllers\RequisitionController@requisitionScanner` | `id ` |  | 
|`admin/requisition/barcode/scan `| `POST `| `App\Http\Controllers\RequisitionController@barcodeRequisitionShow	` | `id ` |   | 
|`admin/requisition_do/view-print/{id}  `| `GET`| `App\Http\Controllers\RequisitionController@barcodeRequisitionShow` | `id ` |  | 
|`admin/requisition-dispatch-order/document/download/{file} `| `GET`| ` App\Http\Controllers\RequisitionDispatchOrderController@downloadFile` | `id ` | | 
|`admin/requisition-dispatch-order/revise/{do} `| `POST `| `App\Http\Controllers\RequisitionDispatchOrderController@reviseDo` | `id ` |  | 
|`admin/requisition-dispatch-order/revisebyrevertback/{do}`| `POST `| `App\Http\Controllers\RequisitionDispatchOrderController@reviseDoAndRevertProduct` | `id ` |  | 
|`admin/requisition-dispatch-order/doreceivedrevise/{do}   `| `POST `| `App\Http\Controllers\RequisitionDispatchOrderController@doReceivedRevise` | `id ` |  | 
|` admin/requisition-dispatch-order/confirm/{do}  `| `POST `| `App\Http\Controllers\RequisitionDispatchOrderController@confirmDo` | `id ` |  | 
|`admin/requisition-dispatch-order/updatedo/{do}	`| `GET`| `App\Http\Controllers\RequisitionDispatchOrderController@updateData	` |  |   | 
|`admin/requisition`| `POST`| `App\Http\Controllers\RequisitionController@index	` | `id ` |   | 
|`admin/requisition/create	`| ` POST`| `App\Http\Controllers\RequisitionController@create` | `id ` |  | 
|` admin/requisition		`| ` POST`| `App\Http\Controllers\RequisitionController@return	` | `id ` |  | 
|`admin/requisition/{requisition}	`| `POST `| `App\Http\Controllers\RequisitionController@store	` | `id ` |  | 
|`admin/requisition/{requisition}/edit	`| ` POST`| `App\Http\Controllers\RequisitionController@show	` | `id ` |  | 
|`admin/requisition/{requisition}	 `| `GET`| `App\Http\Controllers\RequisitionController@destroy	` | `id ` |  | 
|`admin/requisition/{requisition} `| `POST `| `App\Http\Controllers\RequisitionController@update` | `id ` |   | 
|`admin/requisition-product	 `| `GET`| `App\Http\Controllers\RequisitionProductController@create` | `id ` |  | 
|`admin/requisition-product `| `GET`| `  App\Http\Controllers\RequisitionProductController@store	` | `id ` | | 
|`admin/requisition-product/{requisition_product}`| `POST `| `App\Http\Controllers\RequisitionDispatchOrderController@reviseDo` | `id ` |  | 
|`admin/requisition-product/{requisition_product}/edit	`| `POST `| `App\Http\Controllers\RequisitionProductController@edit	` | `id ` |  | 
|`admin/requisition-dispatch-order/doreceivedrevise/{do}   `| `POST `| `App\Http\Controllers\RequisitionProductController@update` | `id ` |  | 
|`  admin/requisition-product/{requisition_product}	  `| `POST `| `App\Http\Controllers\RequisitionProductController@destroy		` | `id ` |  | 
|` admin/requisition-product/{requisition_product}	`| `GET`| `App\Http\Controllers\RequisitionDispatchOrderController@index		` |  |   | 
|`admin/requisition-dispatch-order/create	`| `POST`| ` App\Http\Controllers\RequisitionDispatchOrderController@create	` | `id ` |   | 
|`admin/requisition-dispatch-order/{requisition_dispatch_order}	`| ` POST`| `App\Http\Controllers\RequisitionDispatchOrderController@store		` | `id ` |  | 
|` admin/requisition-dispatch-order/{requisition_dispatch_order}/edit`| ` POST`| `App\Http\Controllers\RequisitionDispatchOrderController@show	` | `id ` |  | 
|`admin/requisition-dispatch-order/{requisition_dispatch_order}`| `POST `| `App\Http\Controllers\RequisitionDispatchOrderController@edit` | `id ` |  | 
|`admin/requisition-dispatch-order/{requisition_dispatch_order}	`| ` POST`| `App\Http\Controllers\RequisitionDispatchOrderController@update` | `id ` |  | 
|` admin/requisition-receive	`| `GET`| `App\Http\Controllers\RequisitionReceiveController@index	` | `id ` |  | 
|`admin/requisition-receive/confirm-delivery/{id} `| `POST `| `App\Http\Controllers\RequisitionReceiveController@confirmReceiveDelivery		` | `id ` |   | 
|`admin/requisition-receive/update-products	 `| `GET`| `App\Http\Controllers\RequisitionReceiveController@updateSubmitted	` | `id ` |  | 
|`admin/requisition-receive/resolve	 `| `GET`| ` App\Http\Controllers\RequisitionReceiveController@resolve	` | `id ` | | 
|`admin/requisition/receive/status	 `| `POST `| `App\Http\Controllers\RequisitionReceiveController@status` | `id ` |  | 

# Sequence and Process Diagram 

![Dhaka Requisition,DO and Product Receiving _page-0001](https://user-images.githubusercontent.com/51045712/230829458-620b14c5-e1a2-4721-af27-cd83ebb07401.jpg)


# Collaboration  Diagram 

![requisition drawio (2)](https://user-images.githubusercontent.com/51045712/230359247-8f01f01b-b993-4548-8c7c-e35cdf21d72f.png)



