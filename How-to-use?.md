## :chart_with_upwards_trend:How to use?
This extension is compatible with the dYdX testnet mainnet.  
Testnet : `https://trade.stage.dydx.exchange`  
Mainnet : `https://trade.dydx.exchange`  
  
:warning:It is recommended to check the operation on a testnet before using it on the mainnet.

### :memo:Connect & Disconnect
The extension is activated when you move to the trade page.  
<img width="311" alt="connect_wallet" src="https://user-images.githubusercontent.com/57611745/168796401-86aecddd-5ff7-42d9-a887-ef52ab154e23.png">


The connection is made by executing two signatures.  
<img width="359" alt="signatures1" src="https://user-images.githubusercontent.com/57611745/168796702-96821c72-7095-4a57-9556-647893abddcb.png">
<img width="360" alt="signatures2" src="https://user-images.githubusercontent.com/57611745/168796722-0473c429-b249-4cdc-8a3b-4c94e5c83449.png">


The connection is disconnected by clicking the Exit button next to the address.  
<img width="306" alt="logout" src="https://user-images.githubusercontent.com/57611745/168797505-a7e32b12-7792-4a78-b9ee-4063abc8f3df.png">

### :memo:Change Currency
<img width="310" alt="market" src="https://user-images.githubusercontent.com/57611745/168852241-5d0dcbd1-bbf1-4a9e-aad9-f675364e6feb.png">

The currency to be traded is displayed.  
You can change the currency from the pull-down menu.  

### :memo:Check Price
<img width="310" alt="bestprice" src="https://user-images.githubusercontent.com/57611745/168852937-7d5aab17-a40d-4e25-b548-5a9045cd9814.png">

The current price of the selected currency is displayed.  
BestAsk, BestBid from the top.

### :memo:Check Positions
<img width="309" alt="positions" src="https://user-images.githubusercontent.com/57611745/168845552-0a744c7d-30c4-46c4-a4d0-c707ce0e84a5.png">

You can check your positions in TradeInfo.  
If All Markets is checked, orders for all markets are displayed.  
Otherwise, the currently selected market position are displayed.  

### :memo:Check Orders
<img width="302" alt="orders" src="https://user-images.githubusercontent.com/57611745/168847014-de5cd996-07e0-4e0f-ab56-c33d07293ccd.png">

Below the positions, the order status is displayed.  
If All Markets is checked, orders for all markets are displayed.  
Otherwise, the currently selected market orders are displayed.  

### :memo:Update Order
<img width="302" alt="orders" src="https://user-images.githubusercontent.com/57611745/168848013-74d75ebd-3d99-448b-9791-a98d3de2f0a0.png">

Clicking on the pen symbol on an order puts you in the Edit Order mode, where you can edit the price.  
Check mark to confirm, cross mark to cancel.

### :memo:Cancel Order
<img width="302" alt="cancel_orders" src="https://user-images.githubusercontent.com/57611745/168850045-119dc0bd-05f9-4a56-8a52-797fda324f8d.png">

#### Cancel One Order
Click on the cross mark of each order to cancel that order.

#### Cancel One Currency Orders
When All Markets is **not checked**, clicking Cancel All will cancel only the order for the currently selected currency.  
In other words, it cancels the currently displayed order.  

#### Cancel All Currency Orders
When All Markets is **checked**, clicking Cancel All will cancel orders in all currencies.  
In other words, it cancels the currently displayed order.

### :memo:Market Order
<img width="305" alt="market_order" src="https://user-images.githubusercontent.com/57611745/168798848-952e095d-fe5c-4ad1-8777-3c9fa33b4428.png">

#### Amount?
Amount is the amount to be ordered.  
Click on a number to add that quantity.  
It is also possible to enter the USD conversion.

#### Close Button?
Clicking the Close button reflects the current position amount.

### :memo:Limit Order
<img width="307" alt="limit_order" src="https://user-images.githubusercontent.com/57611745/168800164-84fcb97f-7df8-497b-9041-9e5cd7f97175.png">

#### Amount?
Amount is the amount to be ordered.  
Click on a number to add that quantity.  
It is also possible to enter the USD conversion.

#### Close Button?
Clicking the Close button reflects the current position amount.

#### Auto Mode?
This mode calculates the limit price from the bestPrice and places an order.  
`BuyPrice = BestBid - SelectSpread `  
`SellPrice = BestAsk + SelectSpread `  

If you do not choose automode, you can set your own price.　  
<img width="297" alt="not_automode" src="https://user-images.githubusercontent.com/57611745/168842621-3905ea5c-43a7-467d-93c3-2d20ebe3b689.png">

#### PostOnly?
This is a limit order only.　　
If the order is to be a market order, it will be cancelled.　　

#### Expiration?
<img width="298" alt="expiration" src="https://user-images.githubusercontent.com/57611745/168843543-889ea6d5-7d3a-462e-b9e8-0a36362f5c04.png">  

You can set an expiration date for your order.  
Units can be selected from second, minute, hour, day, and month.  
Please select 60 seconds or more.  
(Actually, add a few seconds to account for the time it takes for the order to reach the server.)  


