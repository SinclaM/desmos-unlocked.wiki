# 🔧 Tools
Desmos Unlocked uses [Node.js](https://nodejs.org/en/) to build and bundle (using Webpack) TypeScript source code into the JavaScript that is delivered to the browser. The popup UI is written in 'vanilla' TypeScript (i.e. without any frameworks like React, Vue, etc.).

<p align="center">
    <img src="https://user-images.githubusercontent.com/82351204/179380730-e1dd5de1-ce62-4942-b09d-1505487e45cc.png" width="75" />
&nbsp;&nbsp;&nbsp;&nbsp;
    <img src="https://user-images.githubusercontent.com/82351204/179380797-a35bdb3a-d715-445c-ac75-484d8680a9b0.png" width="75" />
&nbsp;&nbsp;&nbsp;&nbsp;
    <img src="https://user-images.githubusercontent.com/82351204/179380884-8e38a592-9b65-47c2-891c-16cd5cc1967f.png" width="75" />
</p>

# 📁 File structure
The `src/` directory contains all of the project's TypeScript source. The extension's background page is built from `src/background/${browser}/background.ts`. The `src/preload/` directory contains the code responsible for the extension's initialization process, containing the content script, `src/preload/content.ts` which (when built) will be injected at `document_start`. The content script injected at `document_idle` is built from `src/content.ts`. `src/utils/` and `src/globals/` house useful modules to be imported by the main entry points. Consult `webpack/webpack.common.js` for more information about the build process.

`public/` contains the various non-TypeScript files that must be copied into the distribution directory in order to be used by the extension. These include the extension manifests, the Desmos Unlocked logo, the popup html and stylesheet, and more.

`webpack/` houses the Webpack configuration files.

Various dotfiles and configuration files for TypeScript and Node are located at the top level of the project.

# ⏳️ Preload
In order to work on all major browsers, Desmos Unlocked's preload behavior differs between browsers supporting manifest v2 and those supporting manifest v3.

The rest of this page under construction 🔨👷. Please come back later!

## Manifest v2 behavior (Firefox, Opera)

## Manifest v3 behavior (Chrome, Edge)

# ✔️ Post-load