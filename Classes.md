In VSL a class represents a type. A group of variables (specifying 'state') and methods to modify that state. VSL's class and inheritance system is [Object-Oriented](https://en.wikipedia.org/wiki/Object-oriented_programming) with a few of VSL's own behaviors.

## Declaring a class
A class is declared using:

```swift
class MyClass {
    // Class body
}
```

## Access modifiers
You can prepend the following modifiers to your class statement to modify access:

| Access Modifier | Same File | Same Module | Different Module | 
|-----------------|-----------|-------------|------------------|
| `public`        | Yes       | Yes         | Yes              |
| none            | Yes       | Yes         | No               |
| `private`       | Yes       | No          | No               |

## Internal Structure
VSL specifies that the fields of a class will be generated in-order without prefixes. This minimizes overhead and allows for easier ABI compatibilities however in cases of dynamic dispatch, certain fields may be appended to help identify v-tables and methods.