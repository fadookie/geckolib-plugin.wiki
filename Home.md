GeckoLib Animation Utils Developer Docs

# Overview
The plugin is built from [src/animation_utils](https://github.com/fadookie/blockbench-plugins/tree/geckolib/src/animation_utils) folder by webpack. Blockbench loads it from the `plugins` folder like other plugins.

# Installing
Pre-requisites: [node.js](https://nodejs.org/en/)

```
cd src/animation_utils
npm install
```

# Running in development
```
npm start
```

Webpack will watch filesystem for changes. Use Blockbench **Filter** > **Plugins** >  **Load Plugin From File** to load plugin from `plugins/animation_utils.js`. Use **Help** > **Developer** > **Reload Plugins** after making changes.

# Publishing
```
npm run build
```
Builds plugin in production mode.

For plugins to go live they must be merged to [JannisX11/blockbench-plugins
](https://github.com/JannisX11/blockbench-plugins) (please check in with me first before sending any PRs there, but feel free to PR to this repo first.)

# Debugging
Blockbench offers the Chrome devloper tools under **Help** > **Developer** > **Open Dev Tools**.

Print debugging via `console.log` is one of the easiest ways to figure out what's going on.

It is possible to use the debugger, although this is more difficult that it usually is for JS apps because breakpoints get reset every time the plugin is re-loaded. I've found it's best to add a log statement, then click on the source code line reference in the console next to the log statement to jump to the source code, then you can set a breakpoint there.

I also recommend using the console as a way to explore the Blockbench API, especially for inspecting [globals](https://github.com/fadookie/blockbench-plugins/blob/geckolib/src/animation_utils/.eslintrc.json#L12-L38).

# Architecture
See the [Official Blockbench Plugins Documentation](https://documentation.blockbench.net/blockbench/) for an intro.

I've found reading the [Blockbench source code](https://github.com/JannisX11/blockbench) to also be one of the most important ways to learn how Blockbench works.

The GeckoLib plugin is layed out as follows:
 * [index.js](https://github.com/fadookie/blockbench-plugins/blob/geckolib/src/animation_utils/index.js) - Main entrypoint for plugin. Contains our call to `Plugin.register` and responsible for loading/unloading all other modules. Also contains misc bits of UI for GeckoLib Model Settings menu and export option.
 * [Easing.js](https://github.com/fadookie/blockbench-plugins/blob/geckolib/src/animation_utils/Easing.js) - Easing function implementations and related metadata.
 * [animationUi.js](https://github.com/fadookie/blockbench-plugins/blob/geckolib/src/animation_utils/animationUi.js) - Monkeypatches for Blockbench [animations.js](https://github.com/JannisX11/blockbench/blob/master/js/animations.js) to implement easing curve keyframe editor UI and various menu tweaks.
 * [armorTemplate.json](https://github.com/fadookie/blockbench-plugins/blob/geckolib/src/animation_utils/armorTemplate.json) - bbmodel for JTK222's armor template, used for new Armor project types.
 * [codec.js](https://github.com/fadookie/blockbench-plugins/blob/geckolib/src/animation_utils/codec.js) - Implementation of `animated_entity_model` ModelFormat/Codec for import/export.
 * [keyframe.js](https://github.com/fadookie/blockbench-plugins/blob/geckolib/src/animation_utils/keyframe.js) - Monkeypatches for [Keyframe](https://github.com/JannisX11/blockbench/blob/master/js/animations.js#L681) class to support easing curve storage and interpolation.
 * [settings.js](https://github.com/fadookie/blockbench-plugins/blob/geckolib/src/animation_utils/settings.js) - Settings model, used for GeckoLib Model Settings menu.
 * [utils.js](https://github.com/fadookie/blockbench-plugins/blob/geckolib/src/animation_utils/utils.js) - Misc utilities. Monkeypatching system.