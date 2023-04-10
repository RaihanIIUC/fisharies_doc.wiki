## Purpose 
Order Module is way to serve the Client demand. With this module system admin will able to sell the processed product to his/her world wide customer. How a order can be placed and what will be processing action he should take and what features order module are providing will discussed in upcoming section . here we will discuss about why and what purpose Order module is serving us.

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

# Features 

* Order Cancelled Ability .
* Order Partial Quantity Return and also Full Order Return and Partial Full Item Return Ability.
* Print the Order Details with Remarks 
* Can Access Order Return List , Order Cancelled List and Order Pending Delivery , Order Delivery Success list from Tab aligned with List table.
* Can Make Payment Using Cash , Check , Bank , Mobile Bank (Bkash , Rocket , Nogod)  .



# Pre Requisite's

1. Product Creation 
 > Production Management , Product List 

2. Client Creation 
> Client Management , Client Create .

3. Stock Availability
> Inventory Management, Stock List .
> Must have to have Stock items to sell 
> to give client requisition of items quantity , you must have to go to Requisition and create a requisition for this client and then you are free to order now.


 # Route Endpoints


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


 # ER Diagram of Database 
![order diagram (8)](https://user-images.githubusercontent.com/51045712/229416361-5fc9bdcd-ec84-49b7-958d-59d361805d38.png)

# Sequence and Process Diagram

![order process flow drawio](https://user-images.githubusercontent.com/51045712/230780274-b2c4adcf-3ed4-4b2d-aada-9206c58131a5.png)

# Collaboration diagram

A collaboration diagram, also known as a communication diagram, is an illustration of the relationships and interactions among ERP objects.
Here is Order Module Collaboration Diagram:
Those objects are : 
1. Party 
 * Modern Trade 
 * Online 
 * Inhouse 
2. Party Products (Only Modern Trade is Capable)
3. Party Products Stock 
4. Dhaka End Stock Inventory .

![order colla'aboaratioln_2023-04-03_16-56-35](https://user-images.githubusercontent.com/51045712/229579001-d88e45a0-49cf-4797-a85f-1b4f1c4c4313.png)


# Calculation 

  ### pack and weight calculations
 the default quantity will be on packet and you have to convert it to weight on kg .
 
sample : 
`($item->quantity * $item->pack->weight) kg` ;
 `($item->pivot->quantity) pack `

  if you want to reverse the calculation and takes quantity in kg : 

 sample : `floor($item->pivot->quantity / $item->pack->weight) pack` ; 
           `($item->pivot->quantity) kg  `
  ### partial Return 
suppose we have 5 ordered item with 150 tk per price and 100 tk discount on this item .
now we want to return only 2 of item . 

`100 / 5 = 20 ` now we get the per product discount and now can calculate the remaining quantity discount : `20 * 3 = 60 ` here `20*2 = 40 ` is returned quantity discount and 60 tk on remaining quantity discount . 

a sample example was given below :

![image](https://user-images.githubusercontent.com/51045712/230823459-fe0f4c98-1995-4347-8778-c01ebae210f5.png)

 