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
