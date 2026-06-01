# Chapter 12: Final Chapter - Build and Release

## Chapter Goal

Turn a demo into a packageable, demo-ready, test-release build.

## Unlocked Skills

- App icon
- Splash screen
- app config
- EAS Build
- preview build
- environment configuration
- release checklist
- new architecture concepts

## Main Quest: ReleaseReady

Choose an existing project to package, preferably `CheckIn` or `MiniNotes`.

Task checklist:

- [ ] Clean up unused code
- [ ] Set the app name
- [ ] Set the icon
- [ ] Set the splash screen
- [ ] Configure permission descriptions
- [ ] Configure EAS
- [ ] Build an Android preview package
- [ ] Write a release checklist

## Practice Mobs

Exercise 1: Change the app name.

Exercise 2: Configure the icon.

Exercise 3: Configure the splash screen.

Exercise 4: Create `eas.json`.

## Boss Fight

Boss: The build fails.

How to beat it:

- Read the first failure reason first.
- Check the Expo SDK version.
- Check whether dependencies are compatible.
- Check permission configuration.
- First make sure `npx expo start` works locally.

## Clear Conditions

- [ ] The app runs stably locally.
- [ ] It has an icon and splash screen.
- [ ] Complete one preview build or record a clear failure reason.
- [ ] Has a release checklist.
- [ ] Can explain Expo managed workflow and bare workflow.

## Loot

Obsidian notes:

- [[EAS Build Guide]]
- [[release checklist]]
- [[React Native new architecture concepts]]

---

Parent: [[English/React Native Learning Guide]]
