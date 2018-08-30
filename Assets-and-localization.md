If you look into our `Podfile` you can see a few pods which are not classic iOS pods as you may know them. Let's look at these 3 pods.

```ruby
pod 'ACKLocalization'
pod 'SwiftGen'
pod 'Smartling.i18n'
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

> All localization enums are generated to `Model/Generated/LocalizedStrings.swift`

#### Pluralization

I guess you know Apple's crazy [Stringsdict](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPInternational/StringsdictFileFormat/StringsdictFileFormat.html) file format right? There is a better way to handle plurals in your apps 💡 See [Smartling.i18n](https://github.com/Smartling/ios-i18n) which can handle plurals without your mind blowed 🤯

---

Continue to [[Dependency injection]] ➡️
