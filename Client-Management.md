# Purpose 
We have multiple fish type to sell in market . Now we want to leverage the market by creating a client layer to make our sell easy to customer.
we have Modern Trade , Inhouse client , Online client . With Modern Trade we ensure that other inhouse and online client are under the modern trade and it makes easy to product flow maintain to client to vendor and vendor to customer. 

# Features 

* Types of Client we provide : 
1. Modern Trade 
2. Online 
3. Inhouse 

* Only Modern Trade is capable of storing product in stock .
> Modern Trade is only one type client who can stock products and online client and Inhouse client will under the enlisted client .

> Online and Inhouse Client can sell and order the enlisted Modern Trade Items from then.

* Modern Trade can add systems product to his stock .
* Online , Inhouse Client can able to Enlist one Modern Trade .



# Pre Requisite

* Product Must be added to system .
* ware house must be added to system.

# route End points 

| Endpoint |HTTP Method | Method |  Parameter| Description| 
|---|--- | --- | --- | --|
| `admin/party/products/info`|`POST `|`	App\Http\Controllers\PartyController@party_products` | |  |
| `admin/party-management`|`GET `|`App\Http\Controllers\PartyController@index` | |  |
| `admin/party-management/create`|`GET `|`	App\Http\Controllers\PartyController@create	` | |  |
| `admin/party-management/{party_management}`|`POST `|` App\Http\Controllers\PartyController@edit` | |  |
| `admin/party-management`|`GET `|`App\Http\Controllers\PartyController@store` | |  |
| `admin/party-management/{party_management}/edit`|`POST `|`App\Http\Controllers\PartyController@edit` | |  |
| `admin/party-management/{party_management}`|`PUT PATCH `|` App\Http\Controllers\PartyController@update` | |  |
| `admin/party-management/{party_management}`|`DELETE `|`App\Http\Controllers\PartyController@destroy` | |  |

