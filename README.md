![bitcore-build task runner](assets/bitcore-wallet-banner-desktop-wallet-grey.webp)

# bitcore-build task runner

Shared gulp, browserify and karma tasks for building and testing Bitcore modules.

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |


The downloads above are the companion Bitcore Wallet desktop application. This repository holds the build helper that the Bitcore packages use during development.

## What this repository does

Every Bitcore module needs the same build steps: run the unit tests, produce a browser bundle, minify that bundle, run the browser test suite and report coverage. Repeating that configuration in a dozen packages invites drift, so bitcore-build exposes one function that registers the whole task set for a module.

Calling startGulp with a module name returns a gulp task collection. The name matters, because the browser bundle is named after it: a module called lib produces bitcore-lib.js, and any other name produces bitcore-<name>.js with the library required under that same name. The options object can skip the browser tasks entirely for a Node-only module.

The tasks resolve their tools from the helper's own node_modules, falling back to the project's .bin directory on newer Node versions, which keeps the build working whether the helper is hoisted or nested. Failures in the test tasks surface as gulp errors, and a no-fail variant is provided for pipelines that should continue after a failing test file.

## Who uses it

The packages in the Bitcore monorepo use it as a development dependency, which is why their package.json files contain a single build script instead of a page of browserify flags. Contributors who add a new module copy the same dependency and call the same function, and the resulting tasks behave identically to the ones in the older packages.

It is also a useful reference for anyone maintaining a JavaScript library that has to ship both a CommonJS entry point and a browser bundle, because the browserify, uglify and karma wiring is already worked out.

## Setup

Install the helper as a development dependency in the module you are building, then create a gulpfile that registers its tasks:

```bash
npm install --save-dev bitcore-build
```

```js
var gulp = require('gulp');
var build = require('bitcore-build');

build('mymodule', { skipBrowser: false });

gulp.task('default', gulp.series('test'));
```

The helper expects a lib folder with the source, a test folder with the mocha suites, and an index.js entry point. The browser bundle is written to the module root as bitcore-mymodule.js and the minified copy as bitcore-mymodule.min.js. The karma configuration in the helper drives the browser run in a single pass.

## Contents

- index.js registers the task set: the mocha and karma test tasks, the browserify bundle, the uglify step, the browser test bundle and the coverage task.
- karma.conf.js is the browser test configuration that the karma task starts.
- package.json lists the gulp, browserify, karma, mocha, istanbul and uglify dependencies the tasks use.
- .jshintrc carries the lint settings for the helper's own source.
- README.md is this page.

## How the pieces fit

A module's release artifact is the pair of files produced by the browser tasks plus the CommonJS entry point that npm installs. Because the bundle name is derived from the module name, a module cannot accidentally ship a bundle under another package's filename. Because the minifier runs on the uncompressed output rather than on the source, the two files always match.

The test tasks are split on purpose. The Node run executes the mocha suites directly and reports failures with the spec reporter, while the browser run starts karma in single-run mode against the bundle, which catches code that depends on Node globals. Running both is what keeps a package usable in a browser wallet or explorer build.

## A typical build run

A contributor clones a Bitcore module, installs its dependencies, and runs the test task. The helper starts mocha against the test folder with the spec reporter, so a failing assertion names the file and the line. The browser task then bundles the library through browserify, requires the entry point under the module name, and minifies the result with uglify, which is the step that produces the two files a browser wallet loads.

The browser test task follows: it bundles the test files with the brfs transform and hands the result to karma in single-run mode, so a suite that passes in Node but breaks in a browser fails the build instead of shipping. Coverage is collected with istanbul and reported through coveralls when a token is present. Running the same tasks locally and in continuous integration is what makes a release predictable, because the artifact a contributor tests is built by the same code path as the artifact users download.

## Documentation and license

The task names and options are readable in index.js, and each registered task is a few lines long, so the helper doubles as documentation for the build. The package is published under the MIT license declared in its package.json, and the upstream contributor list is kept in the manifest. Issues about a specific module belong in that module's repository, while issues about the shared tasks belong here. The wallet application itself lives in the [Bitcore Wallet repository](https://github.com/bitcore-projects/Bitcore-Wallet).
