# Custom User ID

Allow bind custom user-id
```
    AppSerenity.setUserCustomId("UserCustomIdHere"); // max-length = 64 chars
```
_notice: now it just-for-fun, but in future may be useful!_

# Fix InAppPurchase 

```
    String purchaseId = "com.iap.my.id"; // max-length = 128 chars
    float price = 3.99f;
    String currency = "USD"; // 3 chars length
    AppSerenity.fixInAppPurchase( purchaseId, price, currency );
```
_notice: now it just-for-fun, but in future may be useful!_