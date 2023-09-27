Notes to myself on how to build locally and run the build on the simulator. Beats waiting for cloud builds.

1. Run `npx eas build --non-interactive --platform ios --profile simulator --local`. You will need to install Xcode if you haven't already. Same for CocoaPods.
2. The build step produces a tarball, unzip it to get `NWAC.app`
3. Drag `NWAC.app` into the simulator