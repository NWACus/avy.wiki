Notes to myself on how to build locally and run the build on the simulator. Beats waiting for cloud builds.

1. Update `eas.json`, remove the `developmentClient` entry and add the `ios` entry:
```
    "main": {
      // "developmentClient": true,
      "distribution": "internal",
      "channel": "main",
      "ios": {
        "simulator": true
      }
    },
```
2. Run `npx eas build --non-interactive --platform ios --profile main --local`. You will need to install Xcode if you haven't already. Same for CocoaPods.
3. The build step produces a tarball, unzip it to get `NWAC.app`
4. Drag `NWAC.app` into the simulator