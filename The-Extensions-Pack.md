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
### UIDevice
### UIImage
### UIView
### UIViewController


