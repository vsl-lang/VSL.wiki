## Adding a new transformation
A VSL transformation can do a few things:
 - Modify the AST
 - Process the AST to send information to backend

While a short list, there are very powerful things. Type deduction, memory optimizer, and most features are implemented at the transformation level. Besides parsing and code emission, generally all features are implemented at or by transformers.

This quick overview will show how to create a transformer.

### How transformers work
Transformers work in passes. For example the first pass in VSL first populates the AST with metadata (so you can find the parents of an AST node etc.). The second pass registers all the identifiers and creates scopes. The third pass type deducts globals and registers fields. The fourth pass performs expression type deduction and registers these variables and types in their parent scope. Which pass should your transformation go in? It depends on what information it needs, optimally run your transformation as early as possible. Check the [CompilationGroup#compile](https://github.com/vsl-lang/VSL/blob/master/src/index/CompilationGroup.js#L343) method to identify the order of transformation.

### Writing a transformer
To create a transformer create a file (camel case) in the [`src/vsl/transform/passes`](https://github.com/vsl-lang/VSL/tree/master/src/vsl/transform/passes) directory, take a look at the naming conventions used and try to have your class fit that. To create a transformer your file should look like:

`src/vsl/transform/passes/RegisterAThing.js`:

```js
import Transformation from '../transformation';
import TransformError from '../transformError';
import e from '../../errors';
import t from '../../parser/nodes';

/**
 * Clearly explain what this transformation does.
 */
export default class RegisterAThing extends Transformation {
    constructor() {
        super(t.NodeType, "Register::AThing");
    }

    modify(node: Node, tool: ASTTool) {
        /* code */
    }
}
```

in the `super()` call the first argument is the node type that you want this to be called on (`null` makes it called on all nodes). The second argument is the name that the transformation will appear as when debugging. In the `modify` callback is where your code will be