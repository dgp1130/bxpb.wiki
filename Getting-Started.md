This tutorial will show you how to get started with BXPB by:

1. [Creating a new Chrome extension project with a popup window and background script.](#create-a-chrome-extension)
1. [Setting up BXPB](#set-up-bxpb).
1. Defining a simple service using Protocol Buffers.
1. Implementing the service in the background script.
1. Calling the service from the popup window.

This tutorial assumes you have basic familiarity with [NodeJS](https://nodejs.org/), [NPM](https://www.npmjs.com/), [Git](https://git-scm.com/), and [protocol buffers](https://developers.google.com/protocol-buffers). It also assumes that you already have Node and NPM installed on your system. The example uses Unix shell script, which should work for most Unix/Linux and MacOS systems. Windows users may need to tweak some of the commands. Versions are pinned in this example for consistency, later versions of dependencies may work, but have not been fully tested.

This tutorial uses TypeScript and Rollup to build and bundle the Chrome extension. Neither of these tools are strictly required, but provide a straightforward way of getting to simple Chrome extension with the ideal toolchain for BXPB.

This tutorial is performed in the [`getting-started`](https://github.com/dgp1130/bxpb/commits/getting-started) branch and has checkpoints for the relevant steps. You can follow along or skip forward/backward using tags in that branch (for example `git checkout -f getting-started/checkpoint-1` to reset to checkpoint 1). In this branch, the root directory for the example Chrome extension is in `examples/getting-started/`.

If you already have a Chrome extension and you want to use BXPB in it, you can probably jump to [step 2](#set-up-bxpb) and just work in your real project.

## Create a Chrome extension

This will start off by guiding you through creating a new Chrome extension, with a simple popup window and background script.

Start by making a new directory and bootstrapping an NPM package with:

```shell
npm init -y
```

### Initialize TypeScript

We will start by setting up [TypeScript](https://www.typescriptlang.org/). We can bootstrap this by running:

```shell
npm install typescript@3.9.5 @types/chrome@0.0.114 --save-dev
node_modules/.bin/tsc --init
```

This will generate a `tsconfig.json` file with most of the relevant TypeScript settings. This will allow us to compile TypeScript code to JavaScript. It also installs some types for Chrome extension APIs, which will be useful later.

### Add some TypeScript

Now that TypeScript is set up, we can add some code! We'll need two files `popup.ts` and `background.ts`. The former will run in a popup window when the user clicks on the extension's icon, while latter will execute in a different context in the background.

Define a `popup.ts` file with the content:

```typescript
console.log('I am the popup!');
```

Define a `background.ts` file with the content:

```typescript
console.log('I am the background script!');
```

We will also need an HTML file to display for the popup. Add a `popup.html` file with the content:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Popup</title>
  </head>
  <body>
    <h1>I am the popup!</h1>

    <script src="/popup.js"></script>
  </body>
</html>
```

Now that we have all the raw source files we need, it's time to build the extension.

### Initialize Rollup

The next tool we need is a bundler. Sadly, protocol buffers do not yet support ES modules, so we must use CommonJS. Since these protobufs will be used in a Chrome extension, we need a bundler to handle `require()` calls (since Chrome does not know what to do with them). [Rollup](https://rollupjs.org/) serves this purpose, so we start by installing the bundler and the required minimal plugins for a CommonJS TypeScript build.

```shell
npm install rollup@2.14.0 @rollup/plugin-typescript@4.1.2 @rollup/plugin-commonjs@13.0.0 @rollup/plugin-node-resolve@8.0.1 --save-dev
```

Next, create a config file for Rollup at `rollup.config.js`. If you're not familiar with Rollup, don't worry about this part too much as it isn't really important to BXPB itself. All this does is build `popup.ts` and place the result in `build/popup.js`. It does the same to build `background.ts` to `build/background.js`. The resulting files include all their required dependencies to run correctly.

```javascript
import typescript from '@rollup/plugin-typescript';
import resolve from '@rollup/plugin-node-resolve';
import commonjs from '@rollup/plugin-commonjs';

// Handle warnings.
function onwarn(warning, warn) {
    // Protocol buffers use `eval()` which generates a warning in Rollup.
    // Ignore this warning as there's nothing we can do about.
    if (warning.code === 'EVAL') return;
    warn(warning);
}

export default [
    // Build JavaScript for background script.
    {
        input: 'background.ts',
        output: {
            name: 'background',
            file: 'build/background.js',
            sourcemap: 'inline',
            format: 'iife',
        },
        plugins: [
            typescript(),
            resolve({
                browser: true,
            }),
            commonjs({
                extensions: ['.js', '.ts'],
            }),
        ],
        onwarn,
    },

    // Build JavaScript for popup window.
    {
        input: 'popup.ts',
        output: {
            name: 'popup',
            file: 'build/popup.js',
            sourcemap: 'inline',
            format: 'iife',
        },
        plugins: [
            typescript(),
            resolve({
                browser: true,
            }),
            commonjs({
                extensions: ['.js', '.ts'],
            }),
        ],
        onwarn,
    },
];
```

### Add Chrome extension manifest.

One last file is the Chrome extension manifest. This includes metadata about the extension and tells Chrome what files to load and how to load them. Add a new file `manifest.json` with the content:

```json
{
  "name": "BXPB Example",
  "version": "0.0",
  "manifest_version": 2,

  "browser_action": {
      "default_popup": "popup.html"
  },

  "background": {
    "scripts": [ "background.js" ]
  },

  "content_security_policy": "script-src 'self' 'unsafe-eval'; object-src 'self';"
}
```

This includes the name and version info for the extension, as well as tells Chrome to display `popup.html` when the user clicks the extension icon, and to load `background.js` as a background script. It also includes a [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) for the extension. This is as secure as it can be with the **very** notable exception that `eval()` is allowed. This is necessary for protocol buffers that we will add later, as they require the use of `eval()`.

### Executing a build

Now that we have all the pieces together, we just need to stitch them together into a complete build. Add the following build script to `package.json`:

```jsonc
{
  // Other data...
  "scripts": {
    "build": "rollup --config && cp manifest.json popup.html build/",
    // Other scripts...
  },
  // Other data...
}
```

Now you can build the extension by simply running:

```shell
npm run build
```

This will output the compiled extension to the `build/` directory. This folder is entirely generated, so if you are using version control, it should be ignored.

### Installing the extension

To actually install the extension, we need to tell Chrome to load the extension from a local directory. This requires enabling developer mode and loading an unpacked extension. Start by opening your browser to `chrome://extensions` and enabling "Developer mode" by flipping the switch in the top-right.

![Enabling developer mode.](res/getting-started/enable-developer-mode.png)

Then click "Load unpacked" in the top-left, and choose the `build/` directory.

![Loading an unpacked extension.](res/getting-started/load-unpacked.png)

The extension is installed! You can click the <kbd>B</kbd> icon in the top right to view the popup page. You can inspect element with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd> (or <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd> on Mac) to view the console. The background page is also loaded, and you can inspect the view there to see the console for the background script.

This is all one-time set up for the extension. Going forward, any changes to source code only require `npm run build` **and** clicking the "reload" button on `chrome://extensions`.

![Showing the various buttons of an installed Chrome extension.](res/getting-started/installed-extension.png)

Now we have a basic Chrome extension which can be built locally and installed! So far, all this configuration is fairly unrelated to BXPB itself, but necessary to have a usable extension to add it to.

You can compare your set up to [getting-started/checkpoint-1](https://github.com/dgp1130/bxpb/commit/a0fdc8afd3c2d5b243fd9c7caf8bcf0b68244334) to verify correctness.

## Set up BXPB

You should now be at [getting-started/checkpoint-1](https://github.com/dgp1130/bxpb/commit/a0fdc8afd3c2d5b243fd9c7caf8bcf0b68244334). If you want to skip the previous steps, you can use:

```shell
git checkout -f getting-started/checkpoint-1
```