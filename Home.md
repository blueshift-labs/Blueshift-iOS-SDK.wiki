

## Blueshift-Android-SDK ##

Blueshift recently launched its mobile SDK to make it easier for marketers to integrate their mobile app with Blueshift’s near real-time event processing platform and send personalized rich push notifications to their customers. 

The current version of the SDK supports the following features:

1. Native ability to render push notifications. The SDK currently supports the following formats:
   * Banner and lock screen push notifications for iOS
   * Image based push notifications for Android
   * Interactive push notifications - Include to call to actions buttons right within your push notifications
   * Alert box notifications for Android and iOS (coming soon)
   * Send rich push notifications with custom landing pages, images etc. 
2. Ability to send custom JSON directly to your app. 
3. Comprehensive Stats on Push Campaigns - Measure deliverability/views, clicks, orders and revenue for push campaigns.
4. Track daily un-installs by running pre-configured silent push campaigns.
5. Ready integration for basic events like Identity, Product View, Add to Cart, Checkout, Purchase, App Install 
6. Easy single method integration to send custom events relevant to your app
7. Native support to send to events real-time or in batches
8. Sync sending of batch events with Android Alarm manager to ensure optimal battery and network consumption by your app (Available only for Android)



## Integration ##

### 1. Add as module ###
The sdk can be integrated into your application using simple steps.
  1. Clone this project into your machine
  2. Add this project as a library module

### 2. Using .AAR file ###
  1. Download the latest version of `blueshift-android-sdk` file from [here] (#)
  2. Add it into your `/libs` folder.
  3. Modify your `build.gradle` file to contain following code.

```xml
repositories {
    flatDir {
        dirs 'libs'
    }
}

dependencies {
    compile(name: 'blueshift-android-sdk', ext: 'aar')
}
```

### 3. From jCenter ###

// Todo: add the library in jCenter