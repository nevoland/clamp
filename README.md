# Clamp

🦀 Simple function to clamp numerical values.

## Demo

The demo is published on GitHub Pages at [nevoland.github.io/clamp](https://nevoland.github.io/clamp/).

## Usage

The main function is default exported from the main entry-point through an ES6 module:

```js
import { clamp, isClamped } from "@nevoland/clamp";
```

## Installation

Install with the [Node Package Manager](https://www.npmjs.com/@nevoland/clamp):

```bash
npm install @nevoland/clamp
```

## Documentation

Documentation is generated [here](doc/README.md).

## Repository variables

The workflows read these variables:

- `BOT_CLIENT_ID`: Client identifier of the `nevoland` GitHub App, stored with its `BOT_PRIVATE_KEY` secret by `setup-github --bots` (see [Bots](https://github.com/nevoland/setup-github#bots)). Without it, Dependabot updates don't merge on their own, "Update Node" doesn't run, and releases use the workflow's token.
- `PACKAGE_REGISTRY`: Address of the registry that releases publish the package to: `https://registry.npmjs.org`. Without it, [releases](CONTRIBUTING.md#automatic-release) are off. Releases also need the `NPM_TOKEN` secret, unless "Publish release" is a trusted publisher of the package (see [Repository setup](CONTRIBUTING.md#repository-setup)).

`.github/repository-settings.json` sets `PACKAGE_REGISTRY` in its [`variables`](https://github.com/nevoland/setup-github#repository-settings): `npm run setup:github` deletes the repository variables that the file doesn't list, apart from the credentials of bots.

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) describes how to set up, test and release this project, and the conventions its code follows.
