##Deep linking by SDK##

SDK provide default deep linking functionality for push notification categories `buy`, `view_cart` and `promotion` by configuring deep linking URLs at the time of SDK initialization in `AppDelegate`.

Developer can override this behavior by implementing `BlueShifPushDelegate` methods inside `AppDelegate`,

    @interface AppDelegate : UIResponder <UIApplicationDelegate,BlueShiftPushDelegate>

    - (void) buyPushActionWithDetails:(NSDictionary *)details;
Override `buy` button deep linking behavior of `buy` category push notifications.

    - (void) viewPushActionWithDetails:(NSDictionary *)details;
Override `view` button deep linking behavior of `buy` category push notifications.

    - (void) openCartPushActionWithDetails:(NSDictionary *)details;
Override `open cart` button deep linking behavior of `view_cart` category push notifications.

    - (void) buyCategoryPushClickedWithDetails:(NSDictionary *)details;
Override deep linking behavior while clicking on push notification(category `buy`).

    - (void) cartViewCategoryPushClickedWithDetails:(NSDictionary *)details;
Override deep linking behavior while clicking on push notification(category `view_cart`).

    - (void) promotionCategoryPushClickedWithDetails:(NSDictionary *)details;
Override deep linking behavior while clicking on push notification(category `promotion`).


SDK provides deep linking for other custom categories also, just need to pass deep linking url along with push notification payload, SDK will parse and do deep linking by default. Developer can do override this behavior by implementing following delegate

    - (void) handleCustomCategory:(NSString *)categroyName clickedWithDetails:(NSDictionary *)details;   
Override deep linking behavior while clicking on push notification(any custom category).

If developer want deep linking for action button of any custom category need to implement following delegate in `AppDelegate`

    - (void) handlePushActionForIdentifier:(NSString *)identifier withDetails:(NSDictionary *)details;


If developer want to get push notification data payload inside the view controller after deep linking, need to implement `BlueShiftPushParamDelegate` method inside your view controller

    @interface YourViewController : UIViewController<BlueShiftPushParamDelegate>

    - (void)handlePushDictionary:(NSDictionary *)pushDictionary;