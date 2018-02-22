## C Interoperability
VSL is fully interoperable with C functions. VSL doesn't use function-prototypes instead, you can declare a function 'external', as in having its body externally defined. Ensure that parameters and return type are correct (even if some parameters are not used) as you may encounter runtime errors otherwise.

```swift
func puts(cstring: CString) external(puts);
```

### Pointers
Pointers are a special class which are not objects and seamlessly compile to C-pointers. This said, they do use generic-syntax, specifically to specify a pointer of a type `T`, you use `Pointer<T>`. An example of a pointer to an integer:

```
let intPtr: Pointer<Int>
```

The `Pointer` class can be subclassed however it does not support dynamic dispatch by design. To obtain a pointer to an existing value, `Pointer` offers a constructor, `Pointer<T>(to: T)`:

```
let intPtr = Pointer<Int>(to: 1)
```

Pointers **do not** 

### Byte Sequences
In C you often denote byte sequences using `char*` (for strings). VSL has a byte-sequence literal. All characters inside the byte-sequence literal are literally inserted inside the binary and you can obtain a pointer to this sequence. The length is not stored and you must manually specify a null-terminator if appropriate. The syntax for a byte-sequence is:

```js
puts(`Hello, World!\x0A\x00`)
```

`\x00` is an example of the two hex-digit escape codes you can use. Hex escape values must be between 0 and FF inclusive otherwise the sequence will be literally inserted. It may initially be thought that `Pointer<UInt8>` is the correct data type for the byte sequence however the `Pointer` type is semantically unrelated to the byte-sequence. A byte-sequence literal is of type `ByteSequence`. This class has no properties or methods. To interact with the byte-sequence, cast it to a `Pointer` using bit-casts:

```js
let byteSequence: ByteSequence = `Hello, World!\x0A\x00`
let pointer = Pointer<UInt8>::byteSequence

while let char = pointer.dereference(), char != 0 {
    puts(Pointer<UInt8>(to: char))
}
```

There is no difference if an external C-function is declared with `Pointer<UInt8>` or `ByteSequence` however these will not be implicitly converted. It is recommended that external functions accepting strings have `ByteSequence` used as the param type. 