The SDK has 3 different APIs to fetch live content from the Blueshift server. We need to provide a slot name (ex: Editors_Picks_Json) with the API to get the corresponding content.

Following are the sample codes for using the live content API from Blueshift SDK.
### Objective C
```
#import <BlueShift-iOS-SDK/BlueShift.h>

[BlueShiftLiveContent fetchLiveContentByEmail:slotName success:^(NSDictionary *dictionary) {
        // deal with the response dictionary
    } failure:^(NSError *error) {
        // handle error here
    }];

[BlueShiftLiveContent fetchLiveContentByCustomerID:slotName success:^(NSDictionary *dictionary) {
        // deal with the response dictionary
    } failure:^(NSError *error) {
        // handle error here
    }];

[BlueShiftLiveContent fetchLiveContentByDeviceID:slotName success:^(NSDictionary *dictionary) {
        // deal with the response dictionary
    } failure:^(NSError *error) {
        // handle error here
    }];
```

### Swift 3
```
import BlueShift_iOS_SDK

BlueShiftLiveContent.fetch(byEmail: "slotName", success: { (dictionary: [AnyHashable : Any]?) in
            // deal with the response dictionary
        }, failure: { (error: Error?) in
            // handle error here
        })
        
        BlueShiftLiveContent.fetch(byCustomerID: "slotName", success: { (dictionary: [AnyHashable : Any]?) in
            // deal with the response dictionary
        }, failure: { (error: Error?) in
            // handle error here
        })
        
        BlueShiftLiveContent.fetch(byDeviceID: "slotName", success: { (dictionary: [AnyHashable : Any]?) in
            // deal with the response dictionary
        }, failure: { (error: Error?) in
            // handle error here
        })
```