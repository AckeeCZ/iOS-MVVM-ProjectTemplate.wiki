We usually need to use different settings and parameters for different environments. For example API URLs, tokens and keys for 3rd party services, plists for Firebase etc. Our template contains complex set of tools to easily resolve this common issue.

## Schemes
**Scheme == Environment**

You can see 3 schemes in Xcode project. There is special scheme for each environment. We usually use these 3 environments:
1. Development - for development 💡
2. Stage - for testing, QA, presentations for our customers
3. Production - for AppStore

Each scheme contains short pre-build action with 2 commands. At first environment info is written to hidden file which is then used in build phases. Thats because you have no info about running scheme (and scheme == environment) in build phase, so we pass it through a file. Second action is generation of plist preprocess header. This must be done in scheme pre-action to have header available before build starts. Otherwise build would fail.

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

## Build phases
There are 3 build phases connected with environment switching.