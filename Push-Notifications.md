The SDK supports rendering of simple, interactive and rich push notifications. The push notification framework supports custom landing pages and call to action buttons (view/buy). In addition, it also supports alert box notifications. 

The application can override this notification framework by implementing its own notification rendering methods. If the application override the framework, it is important to call/implement the [notification events] (https://github.com/blueshift-labs/Blueshift-Android-SDK/wiki/Events-tracked-by-SDK#notification-tracking-events) to ensure accurate reporting. Below is an overview of the methods the application should override to implement its own notification framework. 

###1. Override Register Remote Notification ###

    - (void)application:(UIApplication*)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData*)deviceToken {
    }


###2. Override Notification Action Delegate###

    - (void)application:(UIApplication *) application handleActionWithIdentifier: (NSString *) identifier    forRemoteNotification: (NSDictionary *) notification completionHandler: (void (^)()) completionHandler {
    }

###3. Override Notification Foreground and Background Fetching Delegate###

    - (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult result))handler {
    }

**Note: This will disable dialog notification rendering**
