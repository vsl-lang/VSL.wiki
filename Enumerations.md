Enumerations represent a finite group of possible parameters. Enumerations are useful when depending on the value you will conditionally execute some code. Additionally, 'associated enumerations' allow you to have different types for a single value.

## Enumerations

Typical enumerations are declared as:

```swift
enum Planets {
    case mercury
    case venus
    case earth
    case mars
    case jupiter
    case saturn
    case uranus
    case neptune
}
```

now if I have a function that, lets say returns the amount of types a planet has been visited. That could take the enumeration as a parameter:

```swift
func howManyVisitsFor(planet: Planets) -> Int { ... }
```

now `howManyVisitsFor(planet:)` can be called using `howManyVisitsFor(planet: Planet.earth)`

### Enumeration Comparisons
One way to check what the value of an enumeration statement is, is to use an `if` statement with the `==`  or `!=` operator:

```swift
if planet == Planet.earth { print("Home sweet home!") }
if planet != Planet.earth { print("Probably not habitable :(") }
```

another way is to use a `switch` statement:

```swift
switch planet {
    case .earth: // ...
}
```

For more information reference the section on [switch statements](https://github.com/vsl-lang/VSL/wiki/Switches).

<!-- This were removed in a beta pre-release. -->
<!-- ### Enumeration Constructors
Enumerations have an initializer in the form of `init(value: T)` where `T` is the type of enumeration. This essentially echos the parameter but you can use it to form delegating initializers.

```swift
enum Planet {
    init?(named name: String) {
        switch name {
            case "Mercury": self.init(value: Planet.mercury)
            case "Venus": self.init(value: Planet.venus)
            case "Earth": self.init(value: Planet.earth)
            case "Mars": self.init(value: Planet.mars)
            case "Jupiter": self.init(value: Planet.jupiter)
            case "Saturn": self.init(value: Planet.saturn)
            case "Uranus": self.init(value: Planet.uranus)
            case "Neptune": self.init(value: Planet.neptune)
            default: return nil
        }
    }
}
```

Now this seems really verbose and it is admittedly. Static functions instead are therefore recommended but inits are still useful in the case you add fields to your enumeration. -->