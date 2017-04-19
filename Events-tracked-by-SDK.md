The SDK supports tracking of certain events - App Open and Notification tracking natively. For these events the application doesn't need to call any method. These methods are available in BlueShiftAppDelegate.

## App open ##

This event is called when the initialization() method is called. This happens each time the users start the application and resume application.

    - (void)trackAppOpen;

The App Open event can be called with additional parameters using the following method: 

    - (void)trackAppOpenWithParameters:(NSDictionary *)parameters;

## Notification tracking events ##

These events enable accurate tracking and statistics around push notifications. If the application uses different framework/methods to render the push notifications, the below methods would need to be implemented to ensure accurate tracking of push notifications. 

### 1. Notification View ###

Called when a push message is received and a notification is displayed to the user.

    - (void)trackPushViewedWithParameters:(NSDictionary *)userInfo canBacthThisEvent:(BOOL)isBatchEvent;

### 2. Notification Click ###

Called when the user clicks on the notification or any button on the notification.

    - (void)trackPushClickedWithParameters:(NSDictionary *)userInfo canBatchThisEvent:(BOOL)isBatchEvent;


