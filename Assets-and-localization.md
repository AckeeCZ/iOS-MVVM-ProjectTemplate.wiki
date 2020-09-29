If you look into our `Podfile` you can see a few pods which are not classic iOS pods as you may know them. Let's look at these 2 pods.

```ruby
pod 'ACKLocalization'
pod 'SwiftGen'
```

### Assets

Do you use `UIImage(named: "icon")` for embedding images or even new image literals? We use more safe and sexy approach - [SwiftGen](https://github.com/SwiftGen/SwiftGen)

Then you can handle images this way

```swift
imageView.image = Asset.icon.image
```

> All assets are generated to `Model/Generated/Assets.swift`

### Localization

We use a few tricks to localize our apps but under the hood it's just good old `Localizable.strings` 😌

All translated strings are downloaded from Google Spreadsheet with defined format via our tool [ACKLocalization](https://github.com/AckeeCZ/ACKLocalization) to `Localizable.strings` files. After that SwiftGen generates nice and error-proof enums which we use in the code.

So instead of 

```swift
titleLabel.text = NSLocalizedString("order_list.title", comment: "")
```

we use

```swift
titleLabel.text = L10n.OrderList.title
```

#### Authentication

As requests to Google Sheets API require authentication (API key or service account) we cannot provide that so the [service account](https://github.com/AckeeCZ/iOS-MVVM-ProjectTemplate/blob/master/Localization/LocalizationServiceAccount.json) we provide is just dummy, so we have some.

Because of that all calls to linked example spreadsheet will fail. To fix that you need to [provide you own API key or service account](https://github.com/AckeeCZ/ACKLocalization#usage).

> All localization enums are generated to `Model/Generated/LocalizedStrings.swift`

#### Pluralization

ACKLocalization generates [Stringsdicts](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPInternational/StringsdictFileFormat/StringsdictFileFormat.html)  and [using it is supereasy](https://github.com/AckeeCZ/ACKLocalization#plural-keys).

---

Continue to [[Dependency injection]] ➡️
