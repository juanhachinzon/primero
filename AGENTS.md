# AGENTS.md

## Cursor Cloud specific instructions

This is a JavaScript fundamentals tutorial repository (no application, no framework). It consists of standalone `.js` lesson files in the `Basic/` directory that are each run individually with `node <filename>`.

### Runtime
- **Node.js v20+** is the only requirement. No npm dependencies to install.
- `Basic/package.json` only sets `"type": "module"` for ES module support; there are no dependencies.

### Running lessons
- ES module files: `node Basic/<filename>.js` (e.g., `node Basic/00-helloworld.js`)
- CommonJS file: `node Basic/30-import-external-modules.cjs`
- Module import demo: `node Basic/29-import-modules.js` (imports from `28-export-modules.js`)

### Known intentional errors
Some lesson files contain intentional runtime errors as part of the teaching material (e.g., `16-functions.js`, `22-classes.js`). These are expected and not bugs.

### Lint / Test / Build
- No linter, test framework, or build system is configured in this repository.
- To verify the environment, run: `node Basic/00-helloworld.js`
