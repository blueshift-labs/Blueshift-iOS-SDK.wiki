##Initializing SDK##

import BlueShift SDK header inside AppDelegate.h file

    #import <BlueShift-iOS-SDK/BlueShift.h>    
    @interface AppDelegate : UIResponder <UIApplicationDelegate, BlueShiftPushDelegate>

add the following code inside `- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {`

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

####Format for deeplinking URL####

`<scheme>://<scheme_identifier>/<view_controller_identifier_1>/../<view_controller_identifi
er_n>`

`<scheme>` ­ the scheme name, usually, app name here.

`<scheme_identifier>` ­ the identifier depicting the scheme ID, usually ,use the bundle
identifier here.

`<view_controller_identifier>` ­ the unique storyboard ID representing the view controller.

An example for a url scheme which perfoms deeplinking through say two view controller (say

viewcontroller1 and viewcontroller2) is as follows:

    blueshiftdemoapp://com.blueshift.demoapp/viewcontroller1/viewcontroller2

##Setting user info##
The `BlueShiftUserInfo` class helps sending the user related details to Blueshift. If the values are set after sign in, then they will be used for building the events params next time onwards. Here is an example of setting retailer customer id and email after user sign in.

    // sign in complete
    [BlueShiftUserInfo sharedUserInfo] setEmail:@"Email ID here"];
    [[BlueShiftUserInfo sharedUserInfo] setRetailerCustomerID:@"Customer ID here"];
    
    // add other user info initializations here.
    
    // It is important to save the instance once an updation is made on BlueShiftUserInfo
    [[BlueShiftUserInfo sharedUserInfo] save];

##Permissions required##
For handling silent push in background mode, app need to enable Remote Notifications in Xcode's Project Editor / Capabilities tab by switching Background Modes to ON and then checking off Remote Notifications.

##Next step##
Next step is to start [tracking events!] (https://github.com/blueshift-labs/Blueshift-iOS-SDK/wiki/Events-tracked-by-SDK)
