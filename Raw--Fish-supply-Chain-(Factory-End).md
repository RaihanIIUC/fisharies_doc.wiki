# purpose 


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



| Endpoint |HTTP Method | Method |  Parameter| Description| 
|---|--- | --- | --- | --|
| `admin/order-history`|`POST`|`OrderController@store` | `party_type` `customer_id` `party_idx` `product_orders` `product_orders.processing_name product_orders.product_id product_orders.product_name product_orders.product_code product_orders.pack_size product_orders.quantity product_orders.quantity_kg product_orders.rate product_orders.discount_in_percentage product_orders.discount_in_amount product_orders.total_price`|We storing Placed Order from Client end with its Ordered Item. |
|  `admin/order-history`  | `GET` | `OrderController@index` | `status`  `customer_type` | pulling all ordered from database and showing it  | 
|` admin/order-history/create `| `GET`|  `OrderController@create` |   | order creation view page|  
|`admin/order-history/{order_history}`| `PUT PATCH`| `OrderController@update` |  | updating specific order  | 
|`admin/order-history/{order_history}`| `DELETE`| `OrderController@destroy` | `id ` | delete specific order with its item | 
|`admin/order-history/{order_history}`| ` GET`| `OrderController@show` | `id ` |  | 
|` admin/order-history/{order_history}/edit`| ` GET`| `OrderController@edit` | `id ` | show edit page from specific order | 
|`admin/order/addproduct/pass`| `POST `| `OrderController@addproduct_pass` | `id ` | sending party products details using ajax | 
|`admin/order/confirm/{id}`| ` POST`| `OrderController@confirm` | `id ` | as after creation of order its in pending list , we confirm it and add it to pending delivery list | 
|` admin/order/delete/{order} `| `POST `| `ProductOrderController@order_delete` | `id ` | delete items of orders | 
|`admin/order/delivery-confirm `| `POST `| `OrderController@orderDelivery` | `id ` | consent confirmation for start delivery confirm  | 
|`admin/order/delivery-cancel  `| `POST `| `OrderController@orderDeliveryCancel` | `id ` | If client wants to cancel the order cancel , this provides this features | 
|` admin/order/delivery-return `| `POST `| ` OrderController@orderDeliveryReturn` | `id ` | if client wants to return the order , delivery return event will call | 
|`admin/order/delivery-success `| `POST `| ` OrderController@orderDeliverySuccess` | `id ` | if he finally wants to deliver it to customer , he must have call this event to sent this to customer delivery success. | 
|`admin/order/print/{id}`| `POST `| `OrderController@print` | `id ` | Printing details of order with its status and other details | 
|` admin/order/product/edit/{id}   `| `POST `| `ProductOrderController@OrderProductUpdate` | `id ` | Edit single product and change the item details event. | 
|`admin/order/singleProduct-return     `| `POST `| `OrderController@ordersingleProductReturn` | `id ` | event to return single / specific item return only or from 100 items he wants to return 40 items or he wants to return full 100 both things will goes with this event. | 



# Sequential and Process Diagram

* Step 0 (Initial) : 

![Raw  Fish supply Chain_page-0001](https://user-images.githubusercontent.com/51045712/230833058-7171baae-8964-4110-8f47-4fa146a4a6ce.jpg)

* Step 1 , Type 1 : 
 
![Processing IQF_page-0001](https://user-images.githubusercontent.com/51045712/230833077-c7abdc8a-1e79-49af-9dcb-27f3b915ece0.jpg)

* step 1 , Type 2 : 

![Block Frozen Processing_page-0001](https://user-images.githubusercontent.com/51045712/230833087-2a81683e-0bf2-4c92-85ca-764d5b76edcc.jpg)

#  Collaboration Diagram 

