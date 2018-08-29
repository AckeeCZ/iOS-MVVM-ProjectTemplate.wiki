We use pluggable AppDelegate to avoid one huge `AppDelegate.swift` file.

AppDelegate usually has a lot of responsibilities:
* Initialize window and root view controller of your application
* Initialize all 3rd party services (FacebookSDK, Firebase etc.)
* Setup UIAppearance
* Register & handle push notifications
* and more...

Thats why we have one app delegate file for each purpose to keep it short and clean.

We use `PluggableApplicationDelegate` from Fernando Martín Ortiz. See his original [original article](https://medium.com/ios-os-x-development/pluggableapplicationdelegate-e50b2c5d97dd) for better understanding why and how exactly we do that 😉

***
Continue to [[Extensions]] ➡️