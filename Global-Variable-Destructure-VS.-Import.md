It is common to see blocks in Gutenberg that use destructured global variable or as an import. At this time it is recommended to use `import` when possible since it is consistent with Core Gutenberg practices.

```js
// Destructured Global Variable.
const { RichText } = wp.blockEditor;
```

```js
// Import.
import { RichText } from '@wordpress/block-editor';
```