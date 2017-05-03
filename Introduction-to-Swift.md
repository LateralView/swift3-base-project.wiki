# Intro to Swift !?

### Easiest definition ever

     var cat: Cat 
     cat = Cat(name: "Mittens")
     
cat is Mittens the Cat. You can simplify that syntax using inferred type like this:

     var cat = Cat(name: "Mittens")

### Using ? after the class name

     var cat: Cat?
     
cat is *NOT* a Cat. cat is defined as Optional of type Cat. Think about it as a box that may or may not contain a Cat. In order to use it you need to unwrap it

You can unwrap the cat by using `if let`

     if let uCat = cat {
     	// there is a cat, it is in uCat
     } else {
     	// there's no cat :(
     }

You can unwrap it using ! after the instance name. By using ! you are forcing the unwrapping. You must be certain that cat will actually contain a Cat or else the app will crash.

     cat = Cat("Mittens")
     cat!.meow()
     
In that case we the programmers *know* that cat exists because we are creating an instance right there. 

### Using ! after the class name

     var item: Cat!
     
The same as before, item is an Optional of type Cat. The difference is in its usage. You can use the variable in the same way you would use it in any other programming language:

     cat.meow()
     
if cat doesn't really exist, it will crash. You can use `let` to unwrap it just like in the previous case, because cat is still an Optional

### Optionals, dictionaries and arrays

You can define an array of cats like this

     var cats: [Cat]
     
By doing it this way you're not actually creating an array, you're just defining a variable of that type. Since `cats` cannot be null, you need to initialize it somewhere. Swift allows you to initialize a `var` or `let` in the `init()` method of any class. You can also do it right there in the definition, like this

     var cats: [Cat] = [Cat]()
     
It is the `[Cat]()` part that actually creates the array instance. You can omit the type since it can be inferred by the compiler

     var cats = [Cat]()
     
OK, so we have a list of Cat. I could access the third cat on that list by using 3 as an index

     let thirdCat = cats[3]
     
thirdCat is a Cat. It is not an Optional. A subscript (in this case, 3) for an Array always returns an instance (or crashes due to an index out of bounds). Dictionaries, on the other hand, are different.

     let dictionary = [Int: Cat]()
     dictionary[101] = Cat(name: "Mittens")
     
     let mittens = dictionary[101]
     
Here `mittens` is actually an Optional. When you access objects stored in a Dictionary, you can get the actual object or nil. Therefore you need to unwrap it. You need to use `if let` or !. In the example it is obvious that there is a cat for the key 101, so we can use ! safely and get the actual instance

     let mittens = dictionary[101]!

### Using ? after a variable or constant

Sometimes you can use ? after a variable to clarify code. For instance

     if let uCat = cat {
     	uCat.meow()
     }
     
We wanted to make the cat meow, but we also wanted to make sure that there was a cat. You can also do it this way

     cat?.meow()
     
This way, if there is a cat it will meow, else nothing will happen.
You can also use ? on the left side of assignments. For example:

     self.button.imageView?.contentMode = .ScaleAspectFill
     
If the button's imageView exists, then it will assign a value to its contentMode property. If the UIImageView does not exist, then the assignment will do nothing.

### Using ??

?? can be read as 'else if nil' expression. It's easy to understand using an example:

     let shouldHide = options["shouldHideSomething"] ?? false
     
The expression to the left must be an Optional. ?? tries to return its unwrapped value. If this Optional is nil, then it returns the result of the right expression instead. In this case, `shouldHide` takes the value stored in the `options` dictionary, but if the dictionary contains no value for that key then it takes `false`. In this situation, `false` becomes the default value when the option value is not explicitly defined.

### Understanding complex examples


     let key: String? = SomePlace.giveMeAKey()
     let dictionary: [String: AnyObject] = SomePlace.giveMeObjects()
     
     if let uKey in key,
        let cat = dictionary[uKey] as! Cat? {
             cat.meow()
        }

In this example we are joining two unwrappings in the same `if`. The first Optional unwrapping is for `key`. If successful, it will proceed to the second unwrapping, which is for the Optional `dictionary[uKey]`. Note that the second expression is using `uKey`, which was unwrapped on the previous step. We know that a dictionary returns an Optional. However, this particular dictionary contains objects of type `AnyObject`. For some reason, we already know that we are actually getting Cats, so we are forcing the casting to `Cat`. You need to keep in mind that the right side of a `if let` expression must always be an Optional.