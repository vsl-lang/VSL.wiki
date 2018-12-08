VSL has a diet preprocessor that you can access using functions prefixed with `#`. 

## `#typeName(<expression>)`
Internally replaced with a string which is the name of the type that `<expression>` resolved to.

Example:

```swift
print(#typeName(1)) // Resolves to 'Int32'
```

## `#position`
Evaluates to a tuple with the signature:

```swift
(source: String, line: Int)
```

where `line` is a one-indexed number indicating the line number that the preprocessor directive was found. The `source` is a string which represents the stream which the preprocessor token was found. This is likely the source file but maybe another token such as `<stdin>`.

Example:

```swift
// example.vsl
print(#position.source + ":" + #position.line)
```

```bash
$ vsl < example.vsl
<stdin>:2
```