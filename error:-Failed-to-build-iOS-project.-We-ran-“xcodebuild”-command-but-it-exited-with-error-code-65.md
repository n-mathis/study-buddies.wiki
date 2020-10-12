# Welcome to the study-buddies wiki!
In case you get this error while running `npx react-native run-ios`:

`error Failed to build iOS project. We ran “xcodebuild” command but it exited with error code 65`

You need to do the following:
1. Change directory to ios folder

`cd ios/`

2. You need to install Pod dependecies, so type the following command line:

`pod install`

That should fix the problem. In case it keeps failing to build the app delete ios/build/ and do all previous steps once again.