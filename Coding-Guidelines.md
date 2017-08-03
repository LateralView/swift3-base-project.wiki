## Programming 101

* Use descriptive names for classes, attributes and events.
* It should not be difficult to understand each class responsibilities
* Do not use hardcode strings. Use localized strings from a Strings class.
* Do not use hardcoded numeric values (aka magic numbers). Use class constants instead
* Beware of spelling errors in identifier names. If you detect one later on, please do find and replace and fix it.
* Keep compile warnings at a minimum
* Avoid using identifiers such as 'cant', 'temp', 'aux' and the like. Even for temporary variables.
* Do not use prefixes in class attributes such as personAge, personName, personAddress.
* Comment your code, for God's sake! Specially tricky or long methods that another person would not easily understand
* Group class attributes by type or related feature. Use the same criteria in the same file, don't mix them up! For instance: outlets, collections, individual objects.
* Group methods using MARK. For instance, group all methods related to a delegate.
* Model objects with encoded numeric properties should use enumerations. Do not delegate to other classes the task of interpreting what code 2103 means.
* By default, all your methods, variables and constants should be private. Only expose as public those items that actually NEED to be public. Beware that delegate methods, and methods called via selectors must be public.

## Keeping up with iOS 

* Stop using XIB and use Storyboards instead (unless absolutely necessary)
* Never use obsolete APIs unless you're targeting an older iOS version
* Do not abuse ! and ?. Learn the actual logic about optionals and use them with full knowledge of what they mean.
* In Swift avoid using prefixes such as 'set' and 'get' in method names. Use variable properties with accessors.
* Latest Apple recommendations indicate that all IBOutlets should be strong
* Do NOT modify view frames directly or add subviews unless you truly know what you're doing. 
* ALWAYS use auto layout.
* Use CocoaPods for all external frameworks that support it. Beware about modifying code from pods, changes might be lost!
* Use the appearance pattern instead of individually setting property values to controls!
* Do not concatenate strings using +. Use string formats. Beware about nullable strings.
* Use print instead of NSLog or DLog unless you actually need to post an event in the system's log. Know their differences.

## Company policy
 
* All apps should use co.lateralview.x as bundle ID. Team should be set as 'Lateral View Technology Srl'
* All code identifiers, code comments and git commits should be in English
* By default we only support the current iOS version and the one before that (unless explicitly stated otherwise)
* Do NOT change your development environment (Xcode version) or iOS version without discussing it first with your colleagues
* A singleton instance of Class should always be Class.shared

## Using git

* When committing, review the changes in each file to determine if that file should be included or not.
* When resolving an issue, include the issue number in the corresponding commit
* One should be able to move HEAD to any commit in the master or develop branches and still be able to compile without errors
* Complex issues should be resolved in their own individual branches, then merged with develop.
* Never commit files that don't really have anything to do with your changes. For instance, storyboards that were automatically updated by Xcode.
* When possible, rebase. Do not merge unless truly necessary.
* When producing a new build, tag the corresponding commit with the build's version number
