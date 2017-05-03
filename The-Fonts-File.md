The purpose of the Fonts file is to provide a central location for all fonts used in the app, with the exception of those specifically used in the storyboard files.

The Fonts file has a simple structure:

```swift
struct Fonts {
    static let primaryFont = UIFont(name: "primary_font", size: 18.0)   
}
```

By keeping all fonts centralized we can make changes easier in the future. Please note that the attribute name is *not* the name of the typeface or its size but the name of its function within the app. Names such as `primary`, `mainHeading`, `tabButtonTitle` are acceptable. Names as `avenir`, `helveticaSmall`, `primaryLarge` are not.