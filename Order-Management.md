Order Module is way to serve the Client demand. 
### WHO CAN ABLE TO PLACE ORDER ? 
1. Modern Trade
2. Online Client
3. Inhouse Client 

Online and Inhouse Client must have to be under a modern trade Client . Only Modern Trade will able store the product in warehouse and sell through order to Online and inhouse Client . 

### On Which Price The Client Will get Item? 
if Its Modern Trade they will get it on their party item stored purchase price . If Its Online Client he will get it on Products previously setted Online selling price and For Inhouse CLient same as Online Client Product has a Inhouse Selling price for Order time uses.

### Is it Allowed for Client to Cancelled or Returned The Order?
If any thing goes wrong and client wants to cancel the order and he is allowed to do it and if he needs to return the order he has two option for him 
1. Partial Return (Only few or one Item Returned)
2. Full Order Return 
if he partially returned any item his discount on whole item will divided by the total and this new discount will applied as new discount for remaining item quantity . on the other hand if it is whole return of the order , then the given discount will be 0 for product wise discount .


 # Route Endpoints


| Endpoint |HTTP Method | Method |  Parameter| Description| 
|---|--- | --- | --- | --|
| `admin/order-history`|`POST`|`OrderController@store` | `party_type` `customer_id` `party_idx` `product_orders` `product_orders.processing_name product_orders.product_id product_orders.product_name product_orders.product_code product_orders.pack_size product_orders.quantity product_orders.quantity_kg product_orders.rate product_orders.discount_in_percentage product_orders.discount_in_amount product_orders.total_price`|dddd |
|  `admin/order-history`  | `GET` | `OrderController@index` | `status`  `customer_type` |  | 
|` admin/order-history/create `| `GET`|  `OrderController@create` | | 
|`admin/order-history/{order_history}`| `PUT PATCH`| `OrderController@update` |  | 
|`admin/order-history/{order_history}`| `DELETE`| `OrderController@destroy` | `id ` |  | 
|`admin/order-history/{order_history}`| ` GET`| `OrderController@show` | `id ` |  | 
|` admin/order-history/{order_history}/edit`| ` GET`| `OrderController@edit` | `id ` |  | 
|` admin/order/confirm/{id}`| `POST `| `OrderController@addproduct_pass` | `id ` |  | 
|`admin/order/addproduct/pass`| `POST `| `OrderController@addproduct_pass` | `id ` |  | 
|`admin/order/confirm/{id}`| ` GET`| `OrderController@confirm` | `id ` |  | 
|` admin/order/create `| `GET`| `ProductOrderController@create` | `id ` |  | 
|` admin/order/delete/{order} `| `POST `| `ProductOrderController@order_delete` | `id ` |  | 
|`admin/order/delivery-confirm `| `POST `| `OrderController@orderDelivery` | `id ` |  | 
|`admin/order/delivery-cancel  `| `POST `| `OrderController@orderDeliveryCancel` | `id ` |  | 
|` admin/order/delivery-return `| `POST `| ` OrderController@orderDeliveryReturn` | `id ` |  | 
|`admin/order/delivery-success `| `POST `| ` OrderController@orderDeliverySuccess` | `id ` |  | 
|` admin/order/discount`| `POST `| `OrderController@orderDiscount` | `id ` |  | 
|`admin/order/payment-info `| `POST `| ` OrderController@orderPayment` | `id ` |  | 
|`admin/order/print/{id}`| `POST `| `OrderController@print` | `id ` |  | 
|` admin/order/product`| `POST `| ` ProductOrderController@warehouse_product_pass ` | `id ` |  | 
|`admin/order/delivery-success `| `POST `| ` OrderController@orderDeliverySuccess` | `id ` |  | 
|` admin/order/product/edit/{id}   `| `POST `| `ProductOrderController@OrderProductUpdate` | `id ` |  | 
|`admin/order/singleProduct-return     `| `POST `| `OrderController@ordersingleProductReturn` | `id ` |  | 


 # ER Diagram of Database 
![order diagram (8)](https://user-images.githubusercontent.com/51045712/229416361-5fc9bdcd-ec84-49b7-958d-59d361805d38.png)

# Sequence Diagram

hello

# Collaboration diagram
![order colla'aboaratioln_2023-04-03_16-56-35](https://user-images.githubusercontent.com/51045712/229579001-d88e45a0-49cf-4797-a85f-1b4f1c4c4313.png)


# Math You need to Know  

  ### pack and weight calculations
 the default quantity will be on packet and you have to convert it to weight on kg .
 
sample : 
`($item->pivot->quantity * $item->pack->weight) kg` ;
 `($item->pivot->quantity) pack `

  if you want to reverse the calculation and takes quantity in kg : 

 sample : `floor($item->pivot->quantity / $item->pack->weight) pack` ; 
           `($item->pivot->quantity) kg  `
  ### partial Return 
suppose we have 5 ordered item with 150 tk per price and 100 tk discount on this item .
now we want to return only 2 of item . 

`100 / 5 = 20 ` now we get the per product discount and now can calculate the remaining quantity discount : `20 * 3 = 60 ` here `20*2 = 40 ` is returned quantity discount and 60 tk on remaining quantity discount . 
 