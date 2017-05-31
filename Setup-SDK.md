##Initializing SDK##

import BlueShift SDK header inside AppDelegate.h file

###Objective C###
    #import <BlueShift-iOS-SDK/BlueShift.h>    
    @interface AppDelegate : UIResponder <UIApplicationDelegate, BlueShiftPushDelegate>

###Swift###
    import BlueShift_iOS_SDK
    class AppDelegate: UIResponder, UIApplicationDelegate, BlueShiftPushDelegate {

add the following code inside `- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {`

###Objective C###
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
     // Override point for customization after application launch.
    
     // Obtain an instance of BlueShiftConfig ...
     BlueShiftConfig *config = [BlueShiftConfig config];
    
     // Set the api Key for the config ...
     [config setApiKey:@"Your API Key here"];
    
     // Set the applications launch Options for SDK to track ...
     [config setApplicationLaunchOptions:launchOptions];

     // Set the Three Predefined DeepLinking URL's ...
     [config setProductPageURL:[NSURL URLWithString:@"Product page URL here"]];
     [config setCartPageURL:[NSURL URLWithString:@"Cart page URL here"]];
     [config setOfferPageURL:[NSURL URLWithString:@"Offer page URL here"]];

     // For Carousel push notification deep linking for each image
     [config setAppGroupID:@"Your App Group ID here"];

     // Set Batch upload interval period in seconds
     [[BlueShiftBatchUploadConfig sharedInstance] setBatchUploadTimer:60.0];
    
     // Initialize the configuration ...
     [BlueShift initWithConfiguration:config];
    
     return YES;
    }

###Swift###

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
        // Override point for customization after application launch.
        
        // Obtain an instance of BlueShiftConfig ...
        let config: BlueShiftConfig = BlueShiftConfig()
        
        // Set the api Key for the config ...
        config.apiKey = "Your API Key here"

        // Set the applications launch Options for SDK to track ...
        config.applicationLaunchOptions = launchOptions

        // Set the Three Predefined DeepLinking URL's ...
        config.productPageURL = NSURL.init(string: "Product page URL here") as URL!
        config.cartPageURL = NSURL.init(string: "Cart page URL here") as URL!
        config.offerPageURL = NSURL.init(string: "Offer page URL here") as URL!

        // For Carousel push notification deep linking for each image
        config.appGroupID = "Your App Group ID here"       

        // Set Batch upload interval period in seconds
        BlueShiftBatchUploadConfig.sharedInstance().batchUploadTimer = 90;
        
        // Initialize the configuration ...
        BlueShift.initWithConfiguration(config)
        
        return true
    }

Learn more about Batch and Real-time events [here] (https://github.com/blueshift-labs/Blueshift-iOS-SDK/wiki/Batch-&-Real-time-events)
####Format for deeplinking URL####

`<scheme>://<scheme_identifier>/<view_controller_identifier_1>/../<view_controller_identifi
er_n>`

`<scheme>` ­ the scheme name, this is generally your application name.

`<scheme_identifier>` ­ the identifier depicting the scheme ID, usually, the bundle
identifier.

`<view_controller_identifier>` ­ the unique storyboard ID representing the view controller.

Below is an example for a url scheme which enables deeplinking through two view controllers (viewcontroller1 and viewcontroller2):

    blueshiftdemoapp://com.blueshift.demoapp/viewcontroller1/viewcontroller2

## Disable functionalities
 if Developer want to disable BlueShift push notification, BlueShift analytics, BlueShift analytics accesssing locations can be configure during SDK Initialization. By default SDK will enable these functionalities.
    
### Objective C
    // Disable BlueShift Push Notification
    [config setEnablePushNotification:NO];
    // Disable BlueShift Analytics accessing location
    [config setEnableLocationAccess:NO];
    // Disable BlueShift Analytics
    [config setEnableAnalytics:NO];

### Swift
    // Disable BlueShift Push Notification
    config.enablePushNotification = false
    // Disable BlueShift Analytics accessing location
    config.enableLocationAccess = false
    // Disable BlueShift Analytics
    config.enableAnalytics = false

###Auto Integration###
Call `+ (void) autoIntegration` after calling `+ (void) initWithConfiguration:(BlueShiftConfig *)config` for making things simpler, it will set `[UIApplication sharedApplication].delegate` to Instance of `BlueShiftAppDelegate` and it will handle all appDelegate methods, developer need not implement any `appDelegate` mehtods.  
But if application try to accesss `[UIApplication sharedApplication].delegate` it will retrun `BlueShiftAppDelegate` instead of `appDelegate` if it cause any trouble go with manual integration.

###Objective C###
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
     // Override point for customization after application launch.
    
     // Obtain an instance of BlueShiftConfig ...
     BlueShiftConfig *config = [BlueShiftConfig config];
    
     // Set the api Key for the config ...
     [config setApiKey:@"Your API Key here"];
    
     // Set the applications launch Options for SDK to track ...
     [config setApplicationLaunchOptions:launchOptions];

     // Set the Three Predefined DeepLinking URL's ...
     [config setProductPageURL:[NSURL URLWithString:@"Product page URL here"]];
     [config setCartPageURL:[NSURL URLWithString:@"Cart page URL here"]];
     [config setOfferPageURL:[NSURL URLWithString:@"Offer page URL here"]];

     // For Carousel push notification deep linking for each image
     [config setAppGroupID:@"Your App Group ID here"];

     // Set Batch upload interval period in seconds
     [[BlueShiftBatchUploadConfig sharedInstance] setBatchUploadTimer:60.0];
    
     // Initialize the configuration ...
     [BlueShift initWithConfiguration:config];
     
     // Auto Integration
     [BlueShift autoIntegration];

     return YES;
    }

###Swift###

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
        // Override point for customization after application launch.
        
        // Obtain an instance of BlueShiftConfig ...
        let config: BlueShiftConfig = BlueShiftConfig()
        
        // Set the api Key for the config ...
        config.apiKey = "Your API Key here"

        // Set the applications launch Options for SDK to track ...
        config.applicationLaunchOptions = launchOptions

        // Set the Three Predefined DeepLinking URL's ...
        config.productPageURL = NSURL.init(string: "Product page URL here") as URL!
        config.cartPageURL = NSURL.init(string: "Cart page URL here") as URL!
        config.offerPageURL = NSURL.init(string: "Offer page URL here") as URL!

        // For Carousel push notification deep linking for each image
        config.appGroupID = "Your App Group ID here"          

        // Set Batch upload interval period in seconds
        BlueShiftBatchUploadConfig.sharedInstance().batchUploadTimer = 90;
        
        // Initialize the configuration ...
        BlueShift.initWithConfiguration(config)
        
        // Auto Integration
        BlueShift.autoIntegration()

        return true
    }

###Manual Integration###
Need to configure Push notification and background event batch upload 

###Objective C###

    - (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(nonnull NSData *)deviceToken {
        [[BlueShift sharedInstance].appDelegate registerForRemoteNotification:deviceToken];
    }

    - (void)application:(UIApplication*)application didFailToRegisterForRemoteNotificationsWithError:(NSError*)error {
        [[BlueShift sharedInstance].appDelegate failedToRegisterForRemoteNotificationWithError:error];
    }

    - (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult result))handler {
        [[BlueShift sharedInstance].appDelegate handleRemoteNotification:userInfo forApplication:application fetchCompletionHandler:handler];
    }

    - (void)application:(UIApplication *)application didReceiveRemoteNotification:(nonnull NSDictionary *)userInfo {
        [[BlueShift sharedInstance].appDelegate application:application handleRemoteNotification:userInfo];
    }

    - (void)application:(UIApplication *)application didReceiveLocalNotification:(nonnull UILocalNotification *)notification {
        [[BlueShift sharedInstance].appDelegate application:application handleLocalNotification:notification];
    }

    - (void)application:(UIApplication *) application handleActionWithIdentifier: (NSString *) identifier forRemoteNotification: (NSDictionary *) notification completionHandler: (void (^)()) completionHandler {  
        [[BlueShift sharedInstance].appDelegate handleActionWithIdentifier:identifier forRemoteNotification:notification completionHandler:completionHandler];
    }

    - (void)applicationDidEnterBackground:(UIApplication *)application {
        // Use this method to release shared resources, save user data, invalidate timers, and store enough application state information to restore your application to its current state in case it is terminated later.
        // If your application supports background execution, this method is called instead of applicationWillTerminate: when the user quits.
        [[BlueShift sharedInstance].appDelegate appDidEnterBackground:application];
    }
 
    - (void)applicationDidBecomeActive:(UIApplication *)application {
        // Restart any tasks that were paused (or not yet started) while the application was inactive. If the application was previously in the background, optionally refresh the user interface.
        [[BlueShift sharedInstance].appDelegate appDidBecomeActive:application];
    }

###Swift###
    func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
        BlueShift.sharedInstance().appDelegate.register(forRemoteNotification: deviceToken)
    }
    
    func application(_ application: UIApplication, didFailToRegisterForRemoteNotificationsWithError error: Error) {
        BlueShift.sharedInstance().appDelegate.failedToRegisterForRemoteNotificationWithError(error)
    }
    
    func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
        BlueShift.sharedInstance().appDelegate.handleRemoteNotification(userInfo, for: application, fetchCompletionHandler: completionHandler)
    }
    
    func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any]) {
        BlueShift.sharedInstance().appDelegate.application(application, handleRemoteNotification: userInfo)
    }
    
    func application(_ application: UIApplication, didReceive notification: UILocalNotification) {
        BlueShift.sharedInstance().appDelegate.application(application, handle: notification)
    }
    
    func application(_ application: UIApplication, handleActionWithIdentifier identifier: String?, forRemoteNotification userInfo: [AnyHashable : Any], completionHandler: @escaping () -> Void) {
        BlueShift.sharedInstance().appDelegate.handleAction(withIdentifier: identifier, forRemoteNotification: userInfo, completionHandler: completionHandler)
    }

    - (void)applicationDidEnterBackground:(UIApplication *)application {
        // Use this method to release shared resources, save user data, invalidate timers, and store enough application state information to restore your application to its current state in case it is terminated later.
        // If your application supports background execution, this method is called instead of applicationWillTerminate: when the user quits.
        [[BlueShift sharedInstance].appDelegate appDidEnterBackground:application];
    }

    - (void)applicationDidBecomeActive:(UIApplication *)application {
        // Restart any tasks that were paused (or not yet started) while the application was inactive. If the application was previously in the background, optionally refresh the user interface.
        [[BlueShift sharedInstance].appDelegate appDidBecomeActive:application];
    }


##Setting user info##
The `BlueShiftUserInfo` class helps sending the user related details to Blueshift. If the values are set after sign in, they will be used for building the events params for all events going forward. Here is an example of setting customer id and email after user sign in.

###Objective C###
    // sign in complete
    [BlueShiftUserInfo sharedInstance] setEmail:@"Email ID here"];
    [[BlueShiftUserInfo sharedInstance] setRetailerCustomerID:@"Customer ID here"];
    
    // add other user info initializations here.
    
    // It is important to save the instance of BlueShiftUserInfo after it has been updated  
    [[BlueShiftUserInfo sharedInstance] save];

###Swift###
    // sign in complete
    BlueShiftUserInfo.sharedInstance().email = "Email ID here"
    BlueShiftUserInfo.sharedInstance().retailerCustomerID = "Customer ID here"

    // add other user info initializations here.

    // It is important to save the instance of BlueShiftUserInfo after it has been updated 
    BlueShiftUserInfo.sharedInstance().save()

##Permissions required##
To receive push notification your application need to enable Push Notification in Xcode's Project editor / Capablities tab by switching Push Notification to ON.

To receive silent push notifications your application needs to enable Remote Notifications in Xcode's Project Editor / Capabilities tab by switching Background Modes to ON and checking Remote Notifications.

[TODO] Insert screenshot 

Next step is to start [Tracking Events] (https://github.com/blueshift-labs/Blueshift-iOS-SDK/wiki/Tracking-Events)
