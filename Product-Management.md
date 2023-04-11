# Purpose 

Product management is a way to make product available for dhaka end used only . Dhaka end product use is Client Enlist of products and to check the stock availability and giving requisition by checking same product stock from cold storage -> bulk storages -> bulk storage.
Using this IQF and block type will be separated from each others and also check stock . it will also has Market name with this customer can identify the products .

# Pre Requisite's
* supply Item must have to be in system .
* Pack Size need to be in system.

### IQF Category 
* Grade Size must need to added to system.

### Block Category 
* Block Grade must be added to system before.
* Block Size must need to be in system before.

# Features 
* Upload Image with Products .
* Choose one category from multiple .
* Search bar with search ability on product code , product market_name , product name , pack size and block_grade and so on.
* Choose among variant .
* Choose One from Supply Item , which are previously added to system.
* for Block category , Choose block grade and block size from select option and system will automatically pick the selected option for this product .

# Batch Code Maker 
 we need seprate batch code for every product on its variants for make connection with factory end cold storage bulk storage .

 `let iqf_variant = ['iqf', 'raw_iqf_shrimp', 'blanched_iqf_shrimp', 'cooked_iqf_shrimp'] `

` let block_variant = ['block_frozen', 'raw_bf_shrimp', 'semi_iqf'] `

### Batch code for IQF type 

`$product->processing_name .'#'. $product->variant .'#'.$product->supplyitem->id .'#'.$p_grade->id.'#'.$p_grade->name.'#'.$product->supplyitem->name`

### Batch code for Block and others 
`$product->processing_name.'#'.$product->variant.'#'.$product->supplyitem->id.'#'.$request->block_id.'#'.$processing_block->block_size.'#'.$request->block_size_id.'#'.$processing_block_size->size.'#'.$product->supplyitem->name;
`
