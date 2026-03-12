## Cursor Cloud specific instructions

This is a JavaScript learning course repository (by Brais Moure). It contains ~31 standalone `.js` files in `Basic/` covering JS fundamentals from "Hello World" through modules.

### Running scripts

Each file is self-contained and executed directly with Node.js:

```
node Basic/00-helloworld.js
```

ES module imports work between files (e.g. `29-import-modules.js` imports from `28-export-modules.js`). The `Basic/package.json` sets `"type": "module"` to enable ESM. One file (`30-import-external-modules.cjs`) uses CommonJS `require()` syntax via the `.cjs` extension.

### No build / lint / test infrastructure

There is no build step, no linter configuration, no test framework, and no npm dependencies. The only `package.json` contains `{"type": "module"}`.

### Known intentional runtime errors

Some educational files (e.g. `16-functions.js`, `22-classes.js`) contain intentional `ReferenceError` examples to teach error concepts. These are expected and not bugs.
