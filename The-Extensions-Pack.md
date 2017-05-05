The extensions pack is a set of extensions for different classes that are commonly used in all apps.

### Data

```swift
func scanValue<T>(start: Int, length: Int) -> T
```
Returns a value from a raw data interval. For instance, it can be used to retrieve UInt8, UInt16 or Int values directly from binary.

```swift
func hexEncodedString() -> String
```
Returns a hexadecimal String representation of the data block

### Date

```swift
var day : Int
```
Returns the current day number.

```swift
var weekDay : Int
```
Returns a Monday-based weekday value defined between 0 and 6

```swift
var yearsSince : Int
```
Returns a number representing the number of years that have passed since the specified date

```swift
func toString(_ format: String) -> String
```
Returns a String value using the specified format string

```swift
static func fromString(_ format: String, _ string: String) -> Date
```
Returns a Date value using the specified format string and input value.

```swift
static func today() -> Date
```
Returns the current day without any time information. 

### String

```swift
var stringByRemovingWhitespaces: String
```
Returns a String value without any whitespaces

```swift
var isValidMail : Bool
```
Returns `true` if the provided String is a valid email address

```swift
var isEmpty : Bool
```
Returns `true` if the String is an empty string or exclusively formed by whitespaces and newline characters

```swift
var isValidInteger : Bool
```
Returns `true` if the String is a valid representation of an integer number.


```swift
func heightWithConstrainedWidth(width: CGFloat, font: UIFont) -> CGFloat
```
Returns the height of a string rendered with the specified font, constrained to the specified width.

### UIDevice

```swift
var isPhone: Bool
```
Returns `true` if the current device is an iPhone

```swift 
var screenType: ScreenType
```
Returns a ScreenType enum value specifying what kind of screen size is available

### UIImage

```swift
func resize(toWidth width: CGFloat) -> UIImage?
```
Returns a resized version of an image, set to the specified width, keeping the previous aspect ratio.

```swift
func imageWithColor(_ color: UIColor) -> UIImage?
```
Returns a 1x1 Image based on a color.

### UIView

```swift
var cornerRadius: CGFloat
```
Sets the corner radius of a view. This is an inspectable property

```swift
var borderWidth: CGFloat
```
Sets the border width of a view. This is an inspectable property

```swift
var borderColor: UIColor?
```
Sets the border color of a view. This is an inspectable property

### UIViewController

```swift
func presentAlert(
        title: String?  = "",
        message: String?,
        buttonTitle: String = Strings.DefaultPositive,
        actions: [UIAlertAction]? = nil
    )
```
Provides a simplified way to display an alert controller.

```swift
func startLoading()
```
Starts the network activity indicator

```swift
func stopLoading()
```
Stops the network activity indicator

```swift
func removeBackButton()
```
Removes a view controller's back button by assigning a bar button item with no associated action

### UITextField

```swift
var placeHolderColor: UIColor?
```
@IBInspectable for changing the textfield placeholder color.