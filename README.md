# first-redux-demo

first redux demo is an application containing JavaScript. The repository layout and entry points below describe the checked-in implementation.

## Repository layout

- `todo/` — 4 tracked file(s); source examples: `todo/index.js`, `todo/todoActionCreators.js`.
- `visibility/` — 4 tracked file(s); source examples: `visibility/index.js`, `visibility/visibilityActionCreators.js`.

## Local setup

Run each package setup block from the repository root. For workspace repositories, install dependencies at the root before running application-specific scripts.

Clone this repository and enter its directory:

```sh
git clone https://github.com/stanleyHayes/first-redux-demo.git
cd first-redux-demo
```

### Node package: `package.json`

Use Node.js and npm.

```sh
npm install
```

- `node index.js` — executes the package entry point.
- The package test script is a placeholder and exits with an error; it does not run an automated test suite.

## Source entry points

- [index.js](index.js)
- [rootReducer.js](rootReducer.js)
- [todo/index.js](todo/index.js)
- [todo/todoActionCreators.js](todo/todoActionCreators.js)
- [todo/todoActionTypes.js](todo/todoActionTypes.js)
- [todo/todoReducer.js](todo/todoReducer.js)
- [visibility/index.js](visibility/index.js)
- [visibility/visibilityActionCreators.js](visibility/visibilityActionCreators.js)

## Development notes

Commands above come from the tracked manifests and source layout. External services and runtime configuration may be required. Documentation updates do not establish that the application is deployed or that its tests pass.
