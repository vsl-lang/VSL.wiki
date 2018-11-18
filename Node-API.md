VSL offers a few ways to communicate with the programming language implementation.

## VSL Interopability API
VSL's interopability API is covered in the [Node.js interopability](https://github.com/vsl-lang/VSL/wiki/Node-Interoperability) section. It is available through:

```js
import * as VSL from 'vsl/interop';

const vslString = new VSL.String("Hello, World!");
vslProcess.stdin.write(vslString.getBuffer());
```

## VSL Source API
To directly access VSL internal classes such as to manually compile VSL files using compilation API's use:

```js
import * as VSL from 'vsl/api';

// VSL classes available:
const group = new VSL.CompilationGroup();
```

Parser nodes would be available through `VSL.Nodes.NodeClassName`. Individual passes are not exported. 

## VSL WASM API
VSL's WASM API is covered in the [WASM](https://github.com/vsl-lang/VSL/wiki/WASM) section however it is available through:

```js
import { VSL } from 'vsl/wasm';

VSL('./compiledVSLFile.wasm')
    .then(instance => /* ... */);
```