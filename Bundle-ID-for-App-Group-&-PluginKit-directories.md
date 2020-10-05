iOS apps use multiple directories both to keep user generate data and share it among other apps. Many of these directories contain a file named .com.apple.mobile_container_manager.metadata.plist. This file contains the bundle id (internal app name) responsible for the directory in question.

This information is important because these directories are named in a GUID format. The metadata plist within them provide the bundle ID name even if the app has been deleted.

<img width="1479" alt="Screen Shot 2020-10-05 at 9 39 50 AM" src="https://user-images.githubusercontent.com/28718987/95087790-22299400-06f0-11eb-8fc2-099455f523c9.png">

References: [https://blog.d204n6.com/2020/09/ios-tracking-bundle-ids-for-containers.html](https://blog.d204n6.com/2020/09/ios-tracking-bundle-ids-for-containers.html)