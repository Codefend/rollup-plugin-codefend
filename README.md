<p align="center">
 <img src="./public/img/logo.png">
</p>

# rollup-plugin-codefend

[![Latest CI workflow status](https://img.shields.io/github/actions/workflow/status/Codefend/rollup-plugin-codefend/ci.yaml)](https://github.com/Codefend/rollup-plugin-codefend/actions/workflows/ci.yaml)
![NPM](https://img.shields.io/npm/dt/rollup-plugin-codefend)
[![npm unpacked size](https://img.shields.io/npm/unpacked-size/rollup-plugin-codefend)](https://www.npmjs.com/package/rollup-plugin-codefend)
![NPM](https://img.shields.io/node/v/rollup-plugin-codefend)
![NPM](https://img.shields.io/npm/l/rollup-plugin-codefend)

Rollup plugin for code obfuscation based on [Codefend](https://www.npmjs.com/package/codefend).

Supports Rollup 3 and 4.

## Installation

Install the plugin in your existing Rollup project:

```bash
npm install -D rollup-plugin-codefend
```

## Usage

### Recommended setup

Add the plugin to your `rollup.config.mjs`. Keep any other plugins and build settings your project needs.

```js
import { codefend } from "rollup-plugin-codefend";

export default {
  input: "src/main.js",
  output: {
    file: "dist/bundle.js",
    format: "esm",
  },
  plugins: [codefend({ parser: { name: "startWithMAndUnderscore" } })],
};
```

### Options

The setup above selects the recommended `m_` convention. Omitting parser settings keeps the existing `codeOnly` default. The plugin transforms file contents; it does not rename files or folders.

See the [Rollup guide](https://codefend.github.io/docs/examples/rollup) for supported options and build behavior, and the [configuration reference](https://codefend.github.io/docs/references/configuration) for transformation and debug settings.

### Naming convention

Use the recommended `m_` convention for application-owned names whose callers you control:

```js
function m_add(m_left, m_right) {
  return m_left + m_right;
}

console.log(m_add(2, 3));
```

Both supported parsers select these `m_` names:

```js
function Ox0(Ox1, Ox2) {
  return Ox1 + Ox2;
}

console.log(Ox0(2, 3));
```

Both versions print `5`. Generated names can vary. See the [naming rules](https://codefend.github.io/docs/basic-usage/naming-conventions/code-naming-convention) for the full convention.

Keep public exports, framework APIs, and external data contracts unchanged, and test the built application.

## Migrate an existing project with AI

Use the [copyable AI migration prompt](https://codefend.github.io/docs/basic-usage/naming-conventions/ai-assisted-migration) to help your coding assistant adopt the naming convention.

## Build behavior

The plugin transforms source modules during Rollup's build, including watch builds. For Vite projects, use [vite-plugin-codefend](https://www.npmjs.com/package/vite-plugin-codefend).

Build with your usual project command, or run:

```bash
npx rollup --config
```

## Examples

Follow the [Rollup example](https://codefend.github.io/docs/examples/rollup) in the Codefend documentation for complete source code, configuration, build commands, and expected output.

## Documentation

- [Codefend documentation](https://codefend.github.io/docs/)
- [All language and build examples](https://codefend.github.io/docs/examples/list)
- [Vite plugin](https://www.npmjs.com/package/vite-plugin-codefend), [esbuild plugin](https://www.npmjs.com/package/esbuild-plugin-codefend), [Rollup plugin](https://www.npmjs.com/package/rollup-plugin-codefend), and [Webpack plugin](https://www.npmjs.com/package/webpack-plugin-codefend)

## Changelog

See the [changelog](https://codefend.github.io/docs/changelog/rollup).

## Contributing

Pull requests and bug reports are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md) for development commands and contribution guidelines.

## License

[MIT](./LICENSE.md)
