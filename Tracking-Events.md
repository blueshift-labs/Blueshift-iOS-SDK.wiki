The SDK supports certain pre-defined events like Identify, Purchase. In addition, your application can send custom events to Blueshift. 

#Event tracking methods#

## 1. Custom Events ##

The `trackEventForEventName` method helps the developer to track custom events created by them with custom attributes.

without parameters:  

    - (void)trackEventForEventName:(NSString *)eventName canBatchThisEvent:(BOOL)isBatchEvent;

    [[BlueShift sharedInstance] trackEventForEventName:@"your_custom_event_name" canBatchThisEvent:YES];

with parameters:  

    - (void)trackEventForEventName:(NSString *)eventName andParameters:(NSDictionary *)parameters canBatchThisEvent:(BOOL)isBatchEvent;

    NSDictionary *params = @{
                                @"name":@"Ross Geller",
                                @"profession":@"paleontologist"
                            }
    [[BlueShift sharedInstance] trackEventForEventName:@"your_custom_event_name" andParameters:params canBatchThisEvent:NO];

## 2. Identify ##

The `identifyUser` event is used for identifying the end-user logged into the app. The primary identifier used to identify a user is device id(recommended to IDFV). The device id is set during the SDK initialization and is automatically sent to Blueshift. In addition to sending the device id, we recommend that you set the email and customer id where ever available. This would ensure that we a user resets the device id, we can still attribute events and generate recommendations. 

    - (void)identifyUserWithDetails:(NSDictionary *)details canBatchThisEvent:(BOOL)isBatchEvent;

    NSDictionary *details = @{
                                @"name":@"Ross Geller",
                                @"profession":@"paleontologist"
                            }

    [[BlueShift sharedInstance] identifyUserWithDetails:details canBatchThisEvent:YES];



    - (void)identifyUserWithEmail:(NSString *)email andDetails:(NSDictionary *)details canBatchThisEvent:(BOOL)isBatchEvent;

    NSDictionary *details = @{
                                @"name":@"Ross Geller",
                                @"profession":@"paleontologist"
                            }

    [[BlueShift sharedInstance] identifyUserWithEmail:@"Your Email ID here" andDetails:details canBatchThisEvent:YES];



## 3. Screen View ##

You may call the `trackScreenViewedForViewController` method to send page_load(screen tracking) event. 

    - (void)trackScreenViewedForViewController:(UIViewController *)viewController canBatchThisEvent:(BOOL)isBatchEvent;

    [[BlueShift sharedInstance] trackScreenViewedForViewController:self canBatchThisEvent:YES];


    - (void)trackScreenViewedForViewController:(UIViewController *)viewController withParameters:(NSDictionary *)parameters canBatchThisEvent:(BOOL)isBatchEvent;

    [[BlueShift sharedInstance] trackScreenViewedForViewController:self withParameters:parametersDictionary canBatchThisEvent:YES];

## 4. Product View ##

The `trackProductViewedWithSKU` method can be used to track views of a particular product. It also takes the common attributes like sku and category id. Developer is also allowed to pass additional parameters as `NSDictionary`.

    - (void)trackProductViewedWithSKU:(NSString *)sku andCategoryID:(NSInteger)categoryID canBatchThisEvent:(BOOL)isBatchEvent;

    [[BlueShift sharedInstance] trackProductViewedWithSKU:@"Product SKU here" andCategoryID:@"Category ID here" canBatchThisEvent:YES/NO];


If any additional parameters are to be sent along.

    - (void)trackProductViewedWithSKU:(NSString *)sku andCategoryID:(NSInteger)categoryID withParameter:(NSDictionary *)parameters canBatchThisEvent:(BOOL)isBatchEvent;

    [[BlueShift sharedInstance] trackProductViewedWithSKU:@"Product SKU here" andCategoryID:@"Category ID here" withParameter:parametersDictionary canBatchThisEvent:YES/NO];

## 5. Add to Cart ##

The `trackAddToCart()` method can be used for tracking add to cart event. This can be called when the add to cart button is clicked. Or when the add to cart API call is complete.

Assume that the `product` object in the following code is an instance of host app's product model.


If any additional parameters are to be sent along.



## 6. Checkout Cart ##

The `trackCheckoutCart()` method tracks the cart checkout event. The first argument to the method is array of products. This product model is included in the SDK. You may create instances and set the values in it using your product instance.

Assume the `cart` object contains all the required values.


If any additional parameters are to be sent along.

## 7. Products purchase ##

The `trackProductsPurchase()` allows the developer to track a completed product purchase.

Assume that the `order' object contains all the required values.


If any additional parameters are to be sent along.


## 8. Purchase cancel ##

The `trackPurchaseCancel()` tracks the cancellation event for an completed order.

Assume the object `order` contains the required fields.


If any additional parameters are to be sent along.


## 9. Purchase return ##
The `trackPurchaseReturn()` method tracks the purchase return. You may call this api once the purchase return Api call is complete.

Assume `order` is an order which is returned.


If any additional parameters are to be sent along.


## 10. Product search ##

The `trackProductSearch()` helps tracking the search events inside host app. Call this method when a search is performed.

The method has 3 implementation, with optional filters and extra arguments.



With optional filters.



With optionalAttr values


## 11. Email List ##

### i. Subscribe for email list ###

The `trackEmailListSubscription()` method can be used for tracking email subscription event.



With optional additional parameters



### ii. Unsubscribe from email list ###

The `trackEmailListUnsubscription()` method can be used for tracking email unsubscription event.


With optional additional parameters


## 12. Subscriptions ##

The APIs under this section is used to track the events on a subscription.

### i. Initialize ###

Initializes the subscription. If the subscription state is `SubscriptionState.START` or `SubscriptionState.UPGRADE` event "subscription_upgrade" is fired, else if the state is `SubscriptionState.DOWNGRADE`, then event "subscription_downgrade" is fired.


With optional additional parameters


### ii. Pause ###

The `trackSubscriptionPause()` method will downgrade your currently active subscription.


With optional additional parameters



### iii. Resume/UnPause ###

The `trackSubscriptionUnpause()` method will downgrade your currently paused subscription.


With optional additional parameters


### iv. Cancel ###

The `trackSubscriptionCancel()` can be used for tracking the cancellation of currently running subscription.


With optional additional parameters

