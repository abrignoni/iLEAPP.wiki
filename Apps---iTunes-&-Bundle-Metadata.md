The /private/var/containers/Bundle/Application/ is the directory is where the .app lives on the device. There's some additional data we can track here about the application itself and who downloaded it onto the device. Along with the .app, there's an iTunesMetadata and BundleMetadata plist file that can list out information such as when the application was downloaded, what version of the app was downloaded, and what AppleID actually downloaded it. 

The .com.apple.mobile_container_manager.metadata.plist file provides the bundle ID.

<img width="1483" alt="Screen Shot 2020-10-05 at 10 01 25 AM" src="https://user-images.githubusercontent.com/28718987/95089175-d24bcc80-06f1-11eb-90ea-ff4e4eb4fd60.png">

References: [https://blog.d204n6.com/2020/09/ios-tracking-bundle-ids-for-containers.html](https://blog.d204n6.com/2020/09/ios-tracking-bundle-ids-for-containers.html)