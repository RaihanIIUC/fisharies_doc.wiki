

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
134