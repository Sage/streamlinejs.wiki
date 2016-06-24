TypeScript support has been added in 2.0.9. It allows you to take advantage of TypeScript's type annotations and related tooling (vscode is awesome 👍) with streamline code.

## Enabling streamline in a TypeScript project

To enable `streamline` in a TypeScript project, just run:

```sh
npm install --save streamline-runtime
````

Streamline does not introduce a different file extension because vscode only supports type annotations in `.ts` files. Instead, it uses the presence of a `streamline-runtime` dependency in the project's `package.json` file to decide if the `.ts` files should go through the `streamline.js` transpilation or not. 

## Compiling files

A first option is to compile files with `_node`:
... more later