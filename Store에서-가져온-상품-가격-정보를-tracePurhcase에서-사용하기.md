## GooglePlay

GooglePlay에서는 http://developer.android.com/google/play/billing/billing_reference.html#getSkuDetails 이 함수를 통해서 상품에 대한 정보를 가져올 수 있다.
이 함수는 JSON 형태의 결과를 반환 하는데 각 필드에 대한 설명은 아래와 같다.

![image](https://raw.githubusercontent.com/hongseok/toastanalytics/master/wiki_images/tracePurchase_1.png)

여기에서 price_amount_micros는 실제 상품의 가격에 1,000,000을 곱한 값이다. 따라서 tracePurchase에서 사용할 경우 이 값을 1,000,000으로 나눠서 사용하면 된다.
그리고 price_currency_code에는 ISO4217 포맷의 통화 정보가 있기 때문에 이 값을 그대로 사용하면 된다.

즉 아래와 아래와 같은 형태로 사용 가능하다.


    // ITEM_CODE는 게임에서 해당 아이템을 구분하기 위해서 임의로 정한 값을 사용하면 됩니다.
    // LEVEL은 현재 사용자의 LEVEL을 넣어주면 됩니다.
 
    GameAnalytics.tracePurhcase(ITEM_CODE, price_amount_micros/1000000, price_amount_micros/1000000, price_currency_code, LEVEL);

--

## Apple

Apple에서는 StoreKit에 있는 SKProduct(https://developer.apple.com/library/ios/documentation/StoreKit/Reference/SKProduct_Reference) 함수를 이용하여 상품에 대한 정보를 가져올 수 있다.
이 함수의 결과로 SKProductResponse를 반환한는데, 여기에 포함된 정보는 아래와 같다.

![image](https://raw.githubusercontent.com/hongseok/toastanalytics/master/wiki_images/tracePurchase_2.png)

상품의 가격정보는 price에 있는 정보를 사용한다.
통화정보는 priceLocale (NSLocale 타입)에서 ISOCurrencyCode를 가져와서 사용한다.

    // ITEM_CODE는 게임에서 해당 아이템을 구분하기 위해서 임의로 정한 값을 사용하면 됩니다.
    // LEVEL은 현재 사용자의 LEVEL을 넣어주면 됩니다.
 
    SKProduct* productInfo = .....
 
    ....
 
    [TAGAnalytics tracePurchase:ITEM_CODE
                        payment:productInfo.price
                       unitCost:productInfo.price
                       currency:[productInfo.priceLocale objectForKey:NSLocaleCurrencyCode]
                          level:LEVEL];
