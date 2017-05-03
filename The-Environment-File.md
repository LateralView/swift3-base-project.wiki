The Environment file is the central location where we keep all the information that depends on the current environment. Examples are endpoints for APIs, secret keys for push notifications services, tokens, and other flags.

This file follows a very simple pattern:

```swift
class Environment {
    
    enum EnvironmentType {
        case production
        case development
    }
    
    var type : EnvironmentType = .development
    
    var apiBaseUrl : String {
        switch type {
        case .production:
            return "http://app.productionServer.com/api"
        case .development:
            return "http://app.developmentServer.com/api"
        }
    }

    var oneSignalAppId : String {
        switch type {
        case .production:
            return "9234jkh2wed1"
        case .development:
            return "76d46c82494b"
        }
    }

    static let shared = Environment()
    
    private init() {        
    }
    
}
```

Environment is a singleton class. The current environment can be changed by assigning a new value to `Environment.shared.type`. Please note there must be a default value, usually set to `.development`. 

