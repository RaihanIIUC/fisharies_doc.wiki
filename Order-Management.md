

 # API Endpoints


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
|` admin/order/delete/{order}   `| `POST `| `ProductOrderController@order_delete` | `id ` |  | 
|`admin/order/delivery-cancel    `| `POST `| `OrderController@orderDeliveryCancel` | `id ` |  | 
|`admin/order/delivery-cancel    `| `POST `| `OrderController@orderDeliveryCancel` | `id ` |  | 

|`admin/order/delivery-cancel    `| `POST `| `OrderController@orderDeliveryCancel` | `id ` |  | 











