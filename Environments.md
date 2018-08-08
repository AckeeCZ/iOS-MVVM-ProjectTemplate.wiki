## Schemes
**Scheme == Environment**

You can see 3 schemes in Xcode project. There is special scheme for each environment. We usually use these 3 environments:
1. Development - for development 💡
2. Stage - for testing, QA, presentations for our customers
3. Production - for AppStore

## Build configurations
Each environment can be built with 3 different build configurations:
1. Debug - for running on dev's device
2. AdHoc - builds for QA
3. AppStore

Besides different build settings like optimization level, bitcode etc. there is different bundle ID for each configuration. We usually use this pattern:
1. Debug - cz.ackee.appName.dev
2. AdHoc - cz.ackee.appName.beta
3. AppStore - com.company.appName

It is tied with code signing settings and it also allows you to install eg. debug and appstore versions on one device.