The Colors file is the central location for all color constants in an app. No color constants should be present anywhere in the app except for this file. This makes it easy to change colors later if needed.

The file consist of a single struct. 

```swift
struct Colors
{
    static let primaryColor = UIColor(colorLiteralRed: 0.5, green: 0.5, blue: 0.5, alpha: 1)
}
```

The naming of the color should be related to its function. For instance `mainTitleTextColor` is better than `primaryRed` because the color might change in the future and no longer be red.
