# Chapter 8: Device Temple - Use Native Capabilities

## Chapter Goal

Use mobile device capabilities so the app is not just a wrapped web page.

## Unlocked Skills

- permission requests
- image picking
- camera
- location
- notifications
- haptic feedback
- file system

## Main Quest: CheckIn

Build a photo and location check-in app.

Task checklist:

- [ ] Create a check-in
- [ ] Add a photo
- [ ] Get the current location
- [ ] Add a note
- [ ] Save history
- [ ] View check-in details
- [ ] Show a message when permission is denied

Data model:

```tsx
type CheckIn = {
  id: string;
  note: string;
  imageUri?: string;
  latitude?: number;
  longitude?: number;
  createdAt: number;
};
```

## Practice Mobs

Exercise 1: Request photo library permission.

Exercise 2: Pick an image and display it.

Exercise 3: Request location permission.

Exercise 4: Show a message when it fails.

## Boss Fight

Boss: The feature crashes after permission is denied.

How to beat it:

- Check permission status before every call.
- Show fallback UI when the user denies permission.
- Do not assume you can always get an image or location.
- Test both iOS and Android.

## Clear Conditions

- [ ] Integrate at least images and location.
- [ ] The app does not crash when the user denies permission.
- [ ] Check-in history can be saved.
- [ ] Can describe the permission request flow.

## Loot

Obsidian notes:

- [[Permission System Guide]]
- [[Expo Image Picker]]
- [[Expo Location]]

---

Parent: [[English/React Native Learning Guide]]
