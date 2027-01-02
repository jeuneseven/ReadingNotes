[Understanding Swift](https://www.hackingwithswift.com/quick-start/understanding-swift)

# Introduction
## The Zen of Swift

- explain why all the key language features are important and useful, so you can understand them in a practical context
- explain why a particular feature is useful in practical software development

## What’s the difference between Swift and SwiftUI?

- Swift: programming language, it’s the words we type into our computer to say what our program should do, can be used in many places, but it’s mostly used for building apps on Apple’s platforms
- SwiftUI: a set of tools that let us describe and control user interfaces 
- Building an app is the process of writing Swift code to control SwiftUI

# Simple types
## Why does Swift have variables?

- allow us to store temporary information in our program, form a key part of almost every Swift program
- Once you create a variable using var, you can change it as often as you want without using var again

## Why is Swift a type-safe language?

- When you create a variable Swift can figure out what type the variable is based on what kind of data you assign to it, and from then on that variable will always have that one specific type
- as programs grow in size and complexity, it becomes impossible to keep the types of your variables in your head at all times, so we’re effectively shifting that work on to Swift instead

## Why does Swift need multi-line strings?

- if you use triple quotes you can write your strings across as many lines as you need, which means the text remains easy to read in your code

## Why does Swift need both Doubles and Integers?

- When creating a numeric variable, Swift decides whether to consider it an integer or a double based on whether you include a decimal point
- Swift is playing it safe: we can both see that 1 plus 1.0 will be 2, but double is a variable so it could be modified to be 1.1 or 3.5 or something else. How can Swift be sure it’s safe to add an integer to a double, how can it be sure you won’t lose the 0.1 or 0.5?

## Why does Swift have string interpolation?

- Swift gives us string interpolation as a way of injecting custom data into strings at runtime: it replaces one or more parts of a string with data provided by us
- Swift is capable of placing any kind of data inside string interpolation

### Reference
[Super-powered string interpolation in Swift 5.0](https://www.hackingwithswift.com/articles/178/super-powered-string-interpolation-in-swift-5-0)

## Why does Swift have constants as well as variables?

- Swift recommend use constants if you created a variable then never changed its value
- The reason for this is about avoiding problems: any variable you create can be changed by you whenever you want and as often as you want, so you lose some control
- Constants don’t let us change values once they are set, so it’s a bit like a contract with Swift: you’re saying “this value matters, don’t let me change it no matter what I do.”

## Why does Swift have type annotations?

- Swift can’t figure out what type should be used
- You want Swift to use a different type from its default
- You don’t want to assign a value just yet

# Complex types
## Why does Swift have arrays?

- create constants and variables of arrays just like other types of data
- If they are variable, you can add to them freely to build up your data over time, or you can remove or even rearrange items if you want
- read values out of arrays using their numerical position, counting from 0: Swift’s arrays are zero-based
- Swift will automatically crash your program if you attempt to read an array using an invalid index

## Why are sets different from arrays in Swift?

- sets are unordered and cannot contain duplicates, whereas arrays retain their order and can contain duplicates
- because sets don’t need to store objects in the order add them, they can instead store them in a seemingly random order that optimizes them for fast retrieval
- arrays must store their items in the order you give them, so to check whether item X exists in an array containing 10,000 items Swift needs to start at the first item and check every single item until it’s found – or perhaps it isn’t found at all
- sets are more useful for times when you want to say “does this item exist?”

### Reference
[Array vs Set: Fundamentals in Swift explained](https://www.avanderlee.com/swift/array-vs-set-differences-explained/)

## How are tuples different from arrays in Swift?

- tuples hold a fixed set of things that can’t be changed
- each value is specifically created by you, so as well as providing a name you also provide a type

## When should you use an array, a set, or a tuple in Swift?

- arrays keep the order and can have duplicates, sets are unordered and can’t have duplicates, and tuples have a fixed number of values of fixed types inside them

## Why does Swift have dictionaries as well as arrays?

- dictionaries let us choose a “key” that identifies the item we want to add, whereas arrays just add each item sequentially
- Dictionaries don’t store our items using an index, but instead they optimize the way they store items for fast retrieval
- can’t be guaranteed that a key in a dictionary exists. This is why reading a value from a dictionary might send back nothing, might have requested a key that doesn’t exist

## Why does Swift have default values for dictionaries?

- let you provide a backup value to use for when the key you ask for doesn’t exist

## Why would you want to create an empty collection?

- sometimes you don’t know all your data up front, and in those cases it’s more common to create an empty collection then add things as you calculate your data

## Why does Swift need enums?

- enums are a way of us saying something to mean something specific and safe. If we had written something and no such case existed, Swift would simply refuse to build our code it doesn’t understand the enum case. Behind the scenes, Swift can store its enum values very simply, so they are much faster to create and store than something like a string

## Why would you want to associate a value with an enum case?

- extra pieces of information that describe the enum case in more detail
- can be attached to every case, or only some cases, each case can have as many associated values as you want, as long as each one has a type
- enums with associated values let us add extra information to an enum case – think of them as being adjectives to a noun, because it lets us describe the thing in more detail

## Why do Swift’s enums have raw values?

- let us use enums just like we normally would, but also attach an underlying value to each case
- Inside our Swift code this mostly won’t have any effect, but it does mean we now have a specific, fixed way of referring to each value for the times we need it

### Reference
[Enum explained in-depth with code examples in Swift](https://www.avanderlee.com/swift/enumerations/)

# Operators and conditions
## Why can’t Swift add a Double to an Int?

- both Double and Int take the same amount of memory to store their number, but Int only stores whole numbers whereas Double can store values after the decimal place
- adding a Double to an Int isn’t safe because the Double can store things the Int can’t and that would be lost in the resulting integer
- although Double uses the same amount of memory to store its value as Int, the way it stores its data is a little fuzzy – it has really great precision with smaller numbers, but increasingly fuzzy precision when you start working with large numbers
- Integers lose the ability to store fractional values, but they gain the ability to store precise values
- it isn’t safe to add a Double to an Int because we lose any numbers after the decimal point, and it isn’t safe to add an Int to a Double because we lose some accuracy
- Swift refuse to automatically convert between its various numeric types – you can’t add an Int and a Double, you can’t multiply a Float and an Int, and so on

## Why does Swift have a dedicated division remainder operator?

- modulo: an operator allows us to calculate the remainder after a division

## Why does Swift need operator overloading?

- Operator overloading allows the same operator – +, *, /, and so on – to do different things depending on what data you use it with, allows us to use these symbols in various places where they would make sense

## Why does Swift have compound assignment operators?

- compound assignment operators are available as a shorthand: a simpler way to write the same thing, less typing for us, less code to read, and also less chance of making mistakes

## How does Swift let us compare many types of data?

- Swift lets us compare many kinds of values out of the box, which means we can check a variety of values for equality and comparison

## What’s the difference between if and else if?

- can make the code easier to read by using else if, which lets us combine the else with the if directly 
- You can have as many else if checks as you want, but you need exactly one if and either zero or one else

## How to check multiple conditions

- Swift gives us && and || for checking multiple conditions at the same time
- any time you mix && and || in a single condition you should almost certainly use parentheses to make the result clear

## When should you use the ternary operator in Swift?

- The ternary operator lets us choose from one of two results based on a condition

## When should you use switch statements rather than if?

- Swift requires that its switch statements are exhaustive, which means you must either have a case block for every possible value to check (e.g. all cases of an enum) or you must have a default case. This isn’t true for if and else if, so you might accidentally miss a case
- When you use switch to check a value for multiple possible results, that value will only be read once, whereas if you use if it will be read multiple times. This becomes more important when you start using function calls, because some of these can be slow
- Swift’s switch cases allow for advanced pattern matching that is unwieldy with if
- if you want to check the same value for three or more possible states, you’ll find folks prefer to use switch rather than if for legibility purposes if nothing else – it becomes clearer that we’re checking the same value repeatedly, rather than writing different conditions

## Why does Swift have two range operators?

- ..< is the half-open range that specifies “up to but excluding” and ... is the closed range operator that specifies “up to and including”, can use a one-sided range to say “give me 1 to the end of the array”, e.g "1..."
- ranges are great for counting through specific values, but they are also helpful for reading groups of items from arrays

### Reference

[Ranges in Swift explained with code examples](https://www.avanderlee.com/swift/ranges-explained/)

# Looping
## Why does Swift use underscores with loops?

- sometimes you don’t actually need the value that is currently being read, which is where the underscore comes in: Swift will recognize you don’t actually need the variable, and won’t make the temporary constant for you

## When should you use a while loop?

- for loops are generally used with finite sequences: we loop through the numbers 1 through 10, or through the items in an array
- while loops can loop until any arbitrary condition becomes false, which allows them until we tell them to stop, we can keep the loop going around until we’re ready to exit

## When should you use a repeat loop?

- repeat: similar to a while loop except it will always run its loop body at least once

## Why would you want to exit a loop?

- Swift’s break keyword lets us exit a loop immediately, regardless of what kind of loop we’re talking about

## Why does Swift have labeled statements?

- Swift’s labeled statements allow us to name certain parts of our code, and it’s most commonly used for breaking out of nested loops

## When to use break and when to use continue

- When we use continue we’re saying “I’m done with the current run of this loop” – Swift will skip the rest of the loop body, and go to the next item in the loop. But when we say break we’re saying “I’m done with this loop altogether, so get out completely.” That means Swift will skip the remainder of the body loop, but also skip any other loop items that were still to come
- like break, you can use continue with labeled statements if you want

## Why would you want to make an infinite loop?

when your app launches it needs to repeat a series of instructions until it’s told to stop:

- Check for any user input
- Run any code you need
- Redraw the screen
- Repeat

# Functions
## What code should be put in a function?

There are three times you’ll want to create your own functions:

- when you want the same functionality in many places. Using a function here means you can change one piece of code and have everywhere that uses your function get updated
- functions are also useful for breaking up code. If you have one long function it can be hard to follow everything that’s going on, but if you break it up into three or four smaller functions then it becomes easier to follow
- swift lets us build new functions out of existing functions, which is a technique called function composition. By splitting your work into multiple small functions, function composition lets us build big functions by combining those small functions in various ways, a bit like Lego bricks

## How many parameters should a function accept?

- when a function takes many parameters – perhaps six or more, you need to start asking whether that function is perhaps doing a bit too much work

## When is the return keyword not needed in a Swift function?

- use the return keyword to send back values from functions
- Swift lets us skip using the return keyword when we have only one expression in our function
    - when our code can be boiled down to a single value, such as true, false, “Hello”, or 19, we call that an expression
    - when we’re performing actions such as creating variables, starting a loop, or checking a condition, then we call that a statement

## How can you return two or more values from a function?



## Why does Swift use parameter labels?



## When should you omit a parameter label?



## When to use default parameters for functions



## When to use variadic functions



## When should you write throwing functions?



## Why does Swift make us use try before every throwing function?



## When should you use inout parameters?



# Closures
## What the heck are closures and why does Swift love them so much?



## Why are Swift’s closure parameters inside the braces?



## How do you return a value from a closure that takes no parameters?



## Why would you want to use closures as parameters?



## Why does Swift have trailing closure syntax?



## When would closures with parameters be used as parameters?



## When would you use closures with return values as parameters to a function?



## When should you use shorthand parameter names?



## How many parameters can a closure take?



## Returning closures from functions



## Why do Swift’s closures capture values?



# Structs
## What’s the difference between a struct and a tuple?



## When should you use a computed property or a stored property?



## When should you use property observers?



## When should you use willSet rather than didSet?



## What’s the difference between a function and a method?



## Why do we need to mark some methods as mutating?



## Why are strings structs in Swift?



## Why do strings behave differently from arrays in Swift?



## How do Swift’s memberwise initializers work?



## When would you use self in a method?



## When should properties be lazy?



## What’s the point of static properties and methods in Swift?



## What’s the point of access control?



# Classes
## Why does Swift have both classes and structs?



## Why don’t Swift classes have a memberwise initializer?



## When would you want to override a method?



## Which classes should be declared as final?



## Why do copies of a class share their data?



## Why do classes have deinitializers and structs don’t?



## Why can variable properties in constant classes be changed?



# Protocols and extensions
## Why does Swift need protocols?



## When should we use protocol inheritance?



## When should you use extensions in Swift?



## When are protocol extensions useful in Swift?



## How is protocol-oriented programming different from object-oriented programming?



# Optionals
## Why does Swift have optionals?



## Why does Swift make us unwrap optionals?



## When to use guard let rather than if let



## When should you force unwrap optionals in Swift?



## Why does Swift need both implicitly unwrapped optionals and regular optionals?



## When should you use nil coalescing in Swift?



## Why is optional chaining so important?



## When should you use optional try?



## Why would you want a failable initializer?



## When is type casting useful in Swift?


