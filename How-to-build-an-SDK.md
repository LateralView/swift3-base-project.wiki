# How to build an SDK

Your app should have at least two different and separate layers:

* Business model classes (stuff like `Animal`, `Cat`, `Dog`...)
* SDK for accessing a remote API (stuff like `getAllAnimals()`) 

Developing an app in layers assumes that the higher layer in a stack will consume services provided by a layer beneath it, and that it will not have any knowledge about how those services are being resolved. It's the concept of *responsibility separation* that's also used when defining classes, but this time is applied to groups of classes usually called `modules` or `packages`. 

Communication between modules should require a minimum number of services, following the well-known mantra of *maximum cohesion and minimum coupling*. That way, each module is more independent from the rest and it can be easily reused among different projects. 

## Building your business model classes

The model objects layer should have as little dependencies with other layers as possible. A typical model class looks like this:

```swift
	class User
	{
	    let id          : String
	    let email       : String
	    var token       : String?
	    
	    init(id: String, email: String)
	    {
	        self.id = id
	        self.email = email
	    }
	}
```

Your business model class will probably consist in a list of attributes which will be the same as in the API specification. Add convenience methods if necessary but remember to keep it simple! Don't add any business logic in them. This might sound counterintuitive but in a client mobile app it makes sense, since business logic should always be coded in the backend.

> * Group your business model classes, separate them from the rest of the classes in the project structure.
> 
> * Make sure you are defining your optionals correctly. In this layer it makes sense using mandatory and optional properties. Do not use optionals like `String!` if possible

## Building the SDK

An API is usually separated into logical groups. For instance, all services related to users could be grouped in a group called *Users*, and so on. Grouping services allows you to spread your code in different files, avoiding having a huge file with hundreds or maybe thousands lines long. Having this in mind, we code the entry point of our SDK

```swift
	class FooSDK
	{
	    static let baseURL    = "http://api.foo.com/"
	    static let instance   = FooSDK()
	    
	    let users             = FooUsers()
	    let shops             = FooShops()
	    let customers         = FooCustomers()
	    
	    var currentUser: User?
	    var isLoggedIn: Bool {
	        return currentUser != nil
	    }
	    
	    private init() {
	    }
	    
	}
```

Then, you only have to code each group of services separately. Each service could be implemented in a separate method such as:

	func authenticateUser(username: String, password: String, handler:(success: Bool) -> () )

This looks good, however you'll see that's even better coding it like this:

	func authenticateUser(credentials: UserCredentials, handler:(success: Bool) -> () )

Why is that? Consider this different situation:

```swift
    func findPlaces(
        query: String,
        latitude: String,
        longitude: String,
        city: String,
        country: String,
        language: String,
        distanceUnit: String,
        handler: (success: Bool, places: [Place]?) -> Void
        )
```

Some services require a big number of arguments. Those arguments might be optional or they might have default values. While Swift allows you to define default values for arguments, therefore making them optative, I think you'll agree that this looks far less clunkier:

```swift
    func findPlaces(
        searchCriteria: SearchCriteria,
        handler: (success: Bool, places: [Place]?) -> Void
        )
```

Centralizing those arguments with a separate class makes code more readable and easy to change in case this is necessary. 

Notice that the handler used to return the asynchronous response from the API is not a generic handler like `(success: Bool, object: AnyObject?) -> ()` but an specific handler for this particular service. By doing it so, any class that uses this service won't need to force cast the generic `AnyObject` response object to the apropriate type (in this case `[Place]?`). This not only comfortable but also conceptually sound: outsider classes should not guess what kind of object they'll receive as response, since that would mean having knowledge of the inner working of the SDK. 

Regarding response handlers, have in mind that a failed request will always return `success` set to `false` and `places` set to `nil`. Therefore, the response object will probably always be defined as an optional.

Having all of these recommendations in mind, the `FooUsers` group of services could look something like this:

```swift
	import Foundation
	import Alamofire
	
	class FooUsers
	{
	    
	    func authenticateUser(credentials: UserCredentials, handler:(success: Bool) -> () )
	    {
	        let URLString = FooSDK.baseURL + "/users/authenticate"
	        let arguments = credentials.serialize()
	        let request = Alamofire.request(.POST, URLString, parameters: arguments, encoding: .JSON, headers: nil)
	        request.responseJSON { (response) -> Void in
	            
	            if let result = response.result.value,
	                let user = User.deserialize(result["user"] as! [String: AnyObject]),
	                let token = result["token"] as! String?
	                where response.response?.statusCode == 200
	            {
	                user.token = token
	                FooSDK.instance.currentUser = user
	                handler(success: true)
	            } else {
	                handler(success: false)
	            }
	        }
	    }
	    
	}
```

I'd like to draw your attention to the `serialize` and `deserialize` methods that we're using in here. These methods are not defined in the model classes because serializing objects into dictionaries requires API specific knowledge such as the names of the keys for each property. Also, different SDKs might use different arguments or key names to represent the same business model objects. This API dependent knowledge belongs in the SDK layer, not in the model layer. That's why we use a category like the following to provide those methods without touching a single line of model class code:

```swift
	private enum Keys: String {
	    case Id    = "_id"
	    case Email = "email"
	}
	
	extension User {
	    
	    static func deserialize(dictionary: [String: AnyObject]) -> User?
	    {
	        if let id = dictionary[Keys.Id.rawValue] as! String?,
	            let email = dictionary[Keys.Email.rawValue] as! String?
	        {
	            return User(id: id, email: email)
	        } else {
	            return nil
	        }
	    }
	    
	    func serialize() -> [String: AnyObject]
	    {
	        return [
	            Keys.Id.rawValue    : self.id,
	            Keys.Email.rawValue : self.email,
	        ]
	    }
	
	}
```

The class extension consists of a static factory method that created `User` instances from a dictionary. Notice that the response object is an optional since the dictionary might not contain all the required keys to instantiate the object. 

Also notice that all string keys are kept in a separate private enumeration since they are used in different methods. Doing it so helps with code consistency.

## Helper code

While building your API you'll probably find out that there are code that's useful to keep handy somewhere. Put that code in `internal` classes or extensions (that'll keep them invisible from outside the module). Examples of this code are:

* **Dealing with dates**: A nice API will probably return date information using a consistent date format, everywhere. You could define an extension for `NSDate` for converting date strings into date objects.

* **Pre-fixed values**: Let's assume that an API service requires an argument of type Int. For instance, a `UserType` argument will accept `1` if the user is an administrator, `2` if the user is a moderator, and `3` when the user is just an standard user. Since any layer above the SDK should ignore API details, it wouldn't be correct to ask for this value. In this case, we can use an enumeration like this:

```swift
	enum UserType: Int {
		case Administrator = 1
		case Moderator = 2
		case Standard = 3
	}
```

This way, if the API suddenly changes and supports new user types or changes their assigned values, you know where to change code and this won't affect any calls to the SDK. For instance, they could have changed numbers with descriptive strings. Updating the SDK would be trivial:

```swift
	enum UserType: String {
		case Administrator = "admin"
		case Moderator = "mod"
		case Standard = "standard"
	}
```

## Wrapping up

* Your business models must not have any API-dependent behavior.
* Use a singleton class as an entry point to your SDK
* Separate services into logical groups.
* Services should not receive a long list of arguments. They should receive business model objects.
* Business model objects are serialized (converted into dictionaries) and deserialized (built from dictionaries) using methods defined in class extension files that are part of the SDK layer.
* Use enumerations for wrapping fixed-value arguments

