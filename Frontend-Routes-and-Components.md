### Our components are organized as follows:
+ `Root`
  + `App`
    + `Header`
    + (main component goes here)
    + `Footer`
    + `SessionPanel`
    + `CartPanel`
    + `ShopPanel`

### The following routes, defined in App, will render components between Header and Footer.
+ `/products`
  + `ProductsIndex`
+ `/product/:title`
  + `ProductShow`
+ `/checkout/cart`
  +`CartItemsIndex`
+ `/category/:name`
  + `CategoryShow`
+ `/account`
  + `AccountInformations`
+ `/product/:productId/review`
  + `ReviewForm`
+ `/`
  + `ProductsIndex`


