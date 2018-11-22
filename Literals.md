## Strings
VSL has a native string literal. Strings are of the `String` class and have a simple internal representation as a UTF-8 byte sequence along with other stored information. A String is unicode aware but to avoid a performance hit, the `String` class will only be unicode-aware when deemed necessary. Strings can be denoted with `""` or `''` however both are exactly the same. Strings support literal newlines within them.

## ByteSequence
For information on the `ByteSequence` literal, see the [C Interopability](https://github.com/vsl-lang/VSL/wiki/C-Interoperability#byte-sequences) section

## Regular Expressions

VSL natively supports regular expressions through the [PCRE library](https://www.pcre.org). You'll need the PCRE library installed for code using regular expressions. Most linux/macOS computers _should_ have this preinstalled but you may want to check it out specifically.

The syntax for a regular expression takes the regular expression code within forward-slashes followed by a series of flags:

<pre><code>let myRegex: Regex = /<em>code</em>/<em>flags</em></code></pre>

You may want to visit the PCRE specification for more information on what PCRE regular expressions can do. Regular expressions are compiled at program startup unless you dynamically create a regular expression using `Regex(compile:flags:)`. Here's a simple regex which matches all substrings within parenthesis:

```
let insideParens = /\([^)]+\)/g
```