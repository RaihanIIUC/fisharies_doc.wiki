# Requisition Module Must Need to Know Info 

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

