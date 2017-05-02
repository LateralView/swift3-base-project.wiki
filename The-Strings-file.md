The Strings file consists of the definition of a Strings struct that contains all hardcoded strings of the app, including format strings, classified into functional groups. 

The basic structure of the file is as follows:

```swift
struct Strings
{
    static let DefaultPositive = "Ok"
    static let DefaultNegative = "Cancel"
    
    struct SignIn {
        static let defaultButtonTitle = NSLocalizedString("sign_in_default_button_title", comment: "")
    }

    struct SignUp {
    }

    struct ForgotPassword {        
    }

    (other structs)
}

```

All of the app strings must be included in this class. No strings should be left hardcoded anywhere, including formatting strings such as `"You are %d years old"`. All NSLocalizedString references in an app should be present in this file. The only strings that will not be present in this file are those contained within Storyboards and XIB files.