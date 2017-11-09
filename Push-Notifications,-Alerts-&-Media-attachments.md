The SDK supports rendering of simple, interactive and rich push notifications. The push notification framework supports custom landing pages, call to action buttons (view/buy) and images, gif, audio, video in iOS version 10 and above. In addition, it also supports alert box notifications. 

The application can override this notification framework by implementing its own notification rendering methods. If the application override the framework, it is important to call/implement the [notification events] (https://github.com/blueshift-labs/Blueshift-iOS-SDK/wiki/Events-tracked-by-SDK#notification-tracking-events) to ensure accurate reporting. Below is an overview of the methods the application should override to implement its own notification framework. 

### Accessing BlueShift Notification Settings ###
If iOS app want to override default BlueShift SDK push notification registration or want to send custom push notification from other notification servers along with BlueShift notification, import the BlueShift notificaton settings or categories and mutate with your own custom notification settings and register it

* For getting BlueShift notification settings

    UIUserNotificationSettings* notificationSettings = [[[BlueShift sharedInstance] pushNotification] notificationSettings];
    [[UIApplication sharedApplication] registerUserNotificationSettings: notificationSettings];
    [[UIApplication sharedApplication] registerForRemoteNotifications];

* For getting BlueShift notification categories and notification types

    NSSet *categories = [[[BlueShift sharedInstance] pushNotification] notificationCategories];
    UIUserNotificationType types = [[[BlueShift sharedInstance] pushNotification] notificationTypes];
    UIUserNotificationSettings *notificationSettings = [UIUserNotificationSettings settingsForTypes:types categories:categories];
    [[UIApplication sharedApplication] registerUserNotificationSettings: notificationSettings];
    [[UIApplication sharedApplication] registerForRemoteNotifications];
If you need your own categories along with BlueShift categories append inside categories set.

* For getting required BlueShift push notification categories

    UIMutableUserNotificationCategory *viewCartCategory = [[[BlueShift sharedInstance] pushNotification] viewCartCategory];
    UIMutableUserNotificationCategory *buyCategory = [[[BlueShift sharedInstance] pushNotification] buyCategory];
    UIMutableUserNotificationCategory *oneButtonAlertCategory = [[[BlueShift sharedInstance] pushNotification] oneButtonAlertCategory];
    UIMutableUserNotificationCategory *twoButtonAlertCategory = [[[BlueShift sharedInstance] pushNotification] twoButtonAlertCategory];
    UIMutableUserNotificationCategory *carouselCategory = [[[BlueShift sharedInstance] pushNotification] carouselCategory];
    UIMutableUserNotificationCategory *carouselAnimationCategory = [[[BlueShift sharedInstance] pushNotification] carouselAnimationCategory];
    
    NSSet *categories = [NSSet setWithObjects:buyCategory, viewCartCategory, oneButtonAlertCategory, twoButtonAlertCategory, carouselCategory, carouselAnimationCategory, nil];
    UIUserNotificationType types = [[[BlueShift sharedInstance] pushNotification] notificationTypes];
    UIUserNotificationSettings *notificationSettings = [UIUserNotificationSettings settingsForTypes:types categories:categories];
    [[UIApplication sharedApplication] registerUserNotificationSettings: notificationSettings];
    [[UIApplication sharedApplication] registerForRemoteNotifications];
If you need your own categories along with BlueShift categories append inside categories set.



### 1. Override Register Remote Notification

    - (void)application:(UIApplication*)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData*)deviceToken {
          [[BlueShift sharedInstance].appDelegate registerForRemoteNotification:deviceToken];
          // Custom Code Here
    }


### 2. Override Notification Action Delegate

    - (void)application:(UIApplication *) application handleActionWithIdentifier: (NSString *) identifier    forRemoteNotification: (NSDictionary *) notification completionHandler: (void (^)()) completionHandler {
    }

### 3. Override Notification Foreground and Background Fetching Delegate

    - (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult result))handler {
    }

### Enable attachment Push notifications in iOS 10 and above
iOS 10 has introduced push notification with images, gif, audio and video. This functionality run under app extension (Notification Service Extension), developer need to set up extension.

### Set up Notification Service Extension
1. In Xcode 8 and above File -> New -> Target
2. Select Notification Service Extension , press Next
3. Fill the details in the pop up and press Finish.(Pop up ask you to add new schema, do it)
4. It will create new group with the name you given. can see in directory panel in x code.
5. Select the newly created target from the project target list
6. You need to configure new bundle id and provisioning profiles for app extension in Apple developer portal.
7. Fill the details in General Tab inside app extension target.
8. Expand newly created group in left panel, it may contain NotificationService.h, NotificationService.m and Info.plist files
9. open Info.plist file and add Application Transport Security

For example, you can add a specific domain like:  

    <key>NSAppTransportSecurity</key>
    <dict>
        <key>NSExceptionDomains</key>
        <dict>
          <key>yourserver.com</key>
          <dict>
             <!--Include to allow subdomains-->
             <key>NSIncludesSubdomains</key>
             <true/>
             <!--Include to allow HTTP requests-->
             <key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
             <true/>
             <!--Include to specify minimum TLS version-->
             <key>NSTemporaryExceptionMinimumTLSVersion</key>
             <string>TLSv1.1</string>
         </dict>
       </dict>
    </dict>

The lazy option is: 

    <key>NSAppTransportSecurity</key>
    <dict>
      <!--Include to allow all connections (DANGER)-->
      <key>NSAllowsArbitraryLoads</key>
      <true/>
    </dict>


Next step is need to install BlueShift-iOS-SDK pod app extension for notification service extension

    target 'APP EXTENSION TARGET NAME' do
      pod 'BlueShift-iOS-Extension-SDK'
    end

### @ Deprecated
If you are using Cocoapod version 1.1 below you can use following way of integration, since version 1.1 onward it doesn't support.

    target 'APP EXTENSION TARGET NAME' do
      pod 'BlueShift-iOS-SDK/AppExtension'
    end

    $ pod install

it will add additional pod files required for app extension

### Objective C

1. open NotificationSevice.h and import header

    `#import <BlueShift-iOS-Extension-SDK/BlueShiftAppExtension.h>`

### @Deprecated
If you are using `pod 'BlueShift-iOS-SDK/AppExtension'` go with

    `#import <BlueShift-iOS-SDK/BlueShiftAppExtension.h>`

2. Call this method for downloading and showing attachment in push notfication  `- (NSArray *)integratePushNotificationWithMediaAttachementsForRequest:(UNNotificationRequest *)request;`

inside NotificationService.m `- (void)didReceiveNotificationRequest:(UNNotificationRequest *)request withContentHandler:(void (^)(UNNotificationContent * _Nonnull))contentHandler {`

     - (void)didReceiveNotificationRequest:(UNNotificationRequest *)request withContentHandler:(void (^)(UNNotificationContent * _Nonnull))contentHandler {

       self.contentHandler = contentHandler;
       self.bestAttemptContent = [request.content mutableCopy];
    
       // Modify the notification content here...
       self.bestAttemptContent.attachments = [[BlueShiftPushNotification sharedInstance] integratePushNotificationWithMediaAttachementsForRequest:request];
    
       self.contentHandler(self.bestAttemptContent);
    }

    - (void)serviceExtensionTimeWillExpire {
        // Called just before the extension will be terminated by the system.
        // Use this as an opportunity to deliver your "best attempt" at modified content, otherwise the original push payload will be used.
        self.bestAttemptContent.attachments = [BlueShiftPushNotification sharedInstance].attachments;
        self.contentHandler(self.bestAttemptContent);
    }

### Swift

1. Create bridge-header file for notification service extension and import
    `#import <BlueShift-iOS-Extension-SDK/BlueShiftAppExtension.h>`

### @Deprecated
If you are using `pod 'BlueShift-iOS-SDK/AppExtension'` go with
 
    `#import <BlueShift-iOS-SDK/BlueShiftAppExtension.h>`

2. Open NotificationService.swift , call this method for downloading and showing attachment in push notification
    `integratePushNotificationWithMediaAttachements(for: UNNotificationRequest)`

Inside NotificationService.swift `override func didReceive(_ request: UNNotificationRequest, withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void) {`

     override func didReceive(_ request: UNNotificationRequest, withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void) {
        self.contentHandler = contentHandler
        bestAttemptContent = (request.content.mutableCopy() as? UNMutableNotificationContent)
        
        if let bestAttemptContent = bestAttemptContent {
            // Modify the notification content here...
            bestAttemptContent.attachments = BlueShiftPushNotification.sharedInstance().integratePushNotificationWithMediaAttachements(for: request) as! [UNNotificationAttachment]
            
            contentHandler(bestAttemptContent)
        }
     }


     override func serviceExtensionTimeWillExpire() {
        // Called just before the extension will be terminated by the system.
        // Use this as an opportunity to deliver your "best attempt" at modified content, otherwise the original push payload will be used.
        bestAttemptContent?.attachments = BlueShiftPushNotification.sharedInstance().attachments
        if let contentHandler = contentHandler, let bestAttemptContent =  bestAttemptContent {
            contentHandler(bestAttemptContent)
        }
     }
    
## Carousel Push Notification (iOS 10 and above)
iOS 10 has introduced customized push notification too by Notification content extension (app extension).
Developer need to add extension like did in Notification service extension for configuring carousel push notification , SDK support animated and non animated push notification with carousel themes, carousel type and theme can be set inside push notification payload.

### Set up Notification Content Extension
1. In Xcode 8 and above File -> New -> Target
2. Select Notification Content Extension , press Next
3. Fill the details in the pop up and press Finish.(Pop up ask you to add new schema, do it)
4. It will create new group with the name you given. can see in directory panel in x code.
5. Select the newly created target from the project target list
6. You need to configure new bundle id and provisioning profiles for app extension in Apple developer portal.
7. Fill the details in General Tab inside app extension target.
8. Expand newly created group in left panel, it may contain NotificationViewController.h, NotificationViewController.m, MainInterface.storyboard and Info.plist files
9. open Info.plist file and add Application Transport Security

For example, you can add a specific domain like:  

    <key>NSAppTransportSecurity</key>
    <dict>
        <key>NSExceptionDomains</key>
        <dict>
          <key>yourserver.com</key>
          <dict>
             <!--Include to allow subdomains-->
             <key>NSIncludesSubdomains</key>
             <true/>
             <!--Include to allow HTTP requests-->
             <key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
             <true/>
             <!--Include to specify minimum TLS version-->
             <key>NSTemporaryExceptionMinimumTLSVersion</key>
             <string>TLSv1.1</string>
         </dict>
       </dict>
    </dict>

The lazy option is: 

    <key>NSAppTransportSecurity</key>
    <dict>
      <!--Include to allow all connections (DANGER)-->
      <key>NSAllowsArbitraryLoads</key>
      <true/>
    </dict>

add NSExtensionAttributes inside NSExtension

UNNotificationExtensionCategory with array items `carousel_animation` and `carousel`

UNNotificationExtensionInitialContentSizeRatio with value 0.7

a sample one below

    <key>NSExtension</key>
    <dict>
        <key>NSExtensionAttributes</key>
        <dict>
            <key>UNNotificationExtensionCategory</key>
            <array>
                <string>carousel_animation</string>
                <string>carousel</string>
            </array>
            <key>UNNotificationExtensionDefaultContentHidden</key>
            <false/>
            <key>UNNotificationExtensionInitialContentSizeRatio</key>
            <real>0.7</real>
        </dict>
        <key>NSExtensionMainStoryboard</key>
        <string>MainInterface</string>
        <key>NSExtensionPointIdentifier</key>
        <string>com.apple.usernotifications.content-extension</string>
    </dict>

Next step is need to install BlueShift-iOS-SDK pod app extension for notification content extension

    target 'APP EXTENSION TARGET NAME' do
      pod 'BlueShift-iOS-Extension-SDK'
    end

### @Deprecated

    target 'APP EXTENSION TARGET NAME' do
      pod 'BlueShift-iOS-SDK/AppExtension'
    end

    $ pod install

it will add additional pod files required for app extension

### Objective C
Open MainInterface.storyboard and remove 'Hello World' UILabel  
Open NotificationViewController.h and import header 

`#import <BlueShift-iOS-Extension-SDK/BlueShiftAppExtension.h>`

### @Deprecated
`#import <BlueShift-iOS-SDK/BlueShiftAppExtension.h>`  
and inherit `NotificationViewController` from `BlueShiftCarousalViewController` instead of `UIViewController`  
call `- (void)showCarouselForNotfication:(UNNotification *)notification` inside `- (void)didReceiveNotification:(UNNotification *)notification` in `NotificationViewController.m`

    - (void)didReceiveNotification:(UNNotification *)notification {
        [self showCarouselForNotfication:notification];
    }

call `- (void)setCarouselActionsForResponse:(UNNotificationResponse *)response completionHandler:(void (^)(UNNotificationContentExtensionResponseOption))completion` inside `[self setCarouselActionsForResponse:response completionHandler:^(UNNotificationContentExtensionResponseOption option) {
        completion(option);
    }];`

    - (void)didReceiveNotificationResponse:(UNNotificationResponse *)response completionHandler:(void (^)(UNNotificationContentExtensionResponseOption))completion {
        [self setCarouselActionsForResponse:response completionHandler:^(UNNotificationContentExtensionResponseOption option) {
        completion(option);
        }];
    }
the file look like

    @implementation NotificationViewController

    - (void)viewDidLoad {
        [super viewDidLoad];
        // Do any required interface initialization here.
    }

    - (void)viewDidAppear:(BOOL)animated {
        [super viewDidAppear:animated];
    }

    - (void)didReceiveNotification:(UNNotification *)notification {
        [self showCarouselForNotfication:notification];
    }

    - (void)didReceiveNotificationResponse:(UNNotificationResponse *)response completionHandler:(void (^)(UNNotificationContentExtensionResponseOption))completion {
        [self setCarouselActionsForResponse:response completionHandler:^(UNNotificationContentExtensionResponseOption option) {
        completion(option);
        }];
    }

    @end

### Swift
Create bridge-header file for notification content extension and import

    `#import <BlueShift-iOS-Extension-SDK/BlueShiftAppExtension.h>`

### @Deprecated
    `#import <BlueShift-iOS-SDK/BlueShiftAppExtension.h>`

Open MainInterface.storyboard and remove 'Hello World' UILabel  
Open NotificationViewController.swift and inherit `NotificationViewController` from `BlueShiftCarousalViewController` instead of `UIViewController`  

file will look like this

    class NotificationViewController: BlueShiftCarousalViewController, UNNotificationContentExtension {
    
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any required interface initialization here.
    }
    
    override func viewDidAppear(_ animated: Bool) {
        super.viewDidAppear(animated)
    }
    
    func didReceive(_ notification: UNNotification) {
        showCarousel(forNotfication: notification)
    }
    
    func didReceive(_ response: UNNotificationResponse, completionHandler completion: @escaping (UNNotificationContentExtensionResponseOption) -> Void) {
        setCarouselActionsFor(response) { (option) in
            completion(option)
        }
    }

    }

### Handling Push notification from multiple push notification servers ###
If you are managing notification from multiple servers, BlueShift notifications can be identify by SDK methods inside push notification extensions.

1. Push notification service extension
* for checking push notification received from blueshift server 
 
    [[BlueShiftPushNotification sharedInstance] isBlueShiftPushNotification:request]
retun 'true' or 'flase'

* for checking attachments downloaded from blueshift notification or not  

    [[BlueShiftPushNotification sharedInstance] hasBlueShiftAttachments]
return 'true' or 'false'

Sample Ojbective C code

    - (void)didReceiveNotificationRequest:(UNNotificationRequest *)request withContentHandler:(void (^)(UNNotificationContent * _Nonnull))contentHandler {
      self.contentHandler = contentHandler;
      self.bestAttemptContent = [request.content mutableCopy];
      if([[BlueShiftPushNotification sharedInstance] isBlueShiftPushNotification:request]) {
         self.bestAttemptContent.attachments = [[BlueShiftPushNotification sharedInstance] integratePushNotificationWithMediaAttachementsForRequest:request];
      } else {
         // Your Custom code comes here
      }
      self.contentHandler(self.bestAttemptContent);
    }

    - (void)serviceExtensionTimeWillExpire {
      // Called just before the extension will be terminated by the system.
      // Use this as an opportunity to deliver your "best attempt" at modified content, otherwise the original push payload will be used.
      if([[BlueShiftPushNotification sharedInstance] hasBlueShiftAttachments]) {
         self.bestAttemptContent.attachments = [BlueShiftPushNotification sharedInstance].attachments;
      } else {
         // code here
      }
      self.contentHandler(self.bestAttemptContent);
    }

2. Push notification content extension
* For checking delivered notification is BlueShift carousel push notification
    [self isBlueShiftCarouselPushNotification:notification]       
return 'true' or 'false'

* For checking action is from BlueShift carousel notification or not
    [self isBlueShiftCarouselActions:response]
retun 'true' or 'false'
    
Sample objective C code

    - (void)viewDidLoad {
      [super viewDidLoad];
      self.appGroupID = @"group.blueshift.app";
    }

    - (void)viewDidAppear:(BOOL)animated {
      [super viewDidAppear:animated];
    }

    - (void)didReceiveNotification:(UNNotification *)notification {
       if([self isBlueShiftCarouselPushNotification:notification]) {
          [self showCarouselForNotfication:notification];
       } else {    
          // Perform your codes here
       }
    }

    - (void)didReceiveNotificationResponse:(UNNotificationResponse *)response completionHandler:(void (^)(UNNotificationContentExtensionResponseOption))completion {
      //Place following codes after your code lines
      if([self isBlueShiftCarouselActions:response]) {
        [self setCarouselActionsForResponse:response completionHandler:^(UNNotificationContentExtensionResponseOption option) {
            completion(option);
       }];
      }
    }
