#### [SwiftLint](https://github.com/realm/SwiftLint)

Well known linter, we use our custom rules defined in `.swiftlint.yml`

#### [SwiftGen](https://github.com/SwiftGen/SwiftGen) & [Smartling.i18n](https://github.com/Smartling/ios-i18n)

Discussed in section [[Assets and localization]]

#### [Firebase & Crashlytics](https://firebase.google.com)

We use Firebase in all our apps at least for analytics, performance monitoring and collecting crashes.

#### [ReactiveSwift](https://github.com/ReactiveCocoa/ReactiveSwift) & [ReactiveCocoa](https://github.com/ReactiveCocoa/ReactiveCocoa)

The only reason why we prefer ReactiveSwift to RxSwift is historical reason. We used reactive programming long before swift was introduced and the only reactive framework available in that time was ReactiveCocoa. Then we switched to swift and continued using its swift version and here we are 😊  Both frameworks are very, very similar so if you are familiar with RxSwift, you will have no problem with ReactiveSwift and vice versa.

#### [Alamofire](https://github.com/Alamofire/Alamofire)

Anyone using something different for networking? Networking == Alamofire ❤️ 

#### [ACKategories](https://github.com/AckeeCZ/ACKategories)

Our awesome set of swift extensions and tools. We wrote a lot of blog posts about these tools, [check it out](https://www.ackee.cz/blog/en/category/ios/).

#### [SnapKit](https://github.com/SnapKit/SnapKit)

We hate interface builder, storyboard, xib or whatever you call it. We have reasons. Feel free to use it but don't try to convince us 😄  We build our layouts using SnapKit which is nice DSL for easier autolayout definition.

---

Continue to [[Environments]] ➡️
