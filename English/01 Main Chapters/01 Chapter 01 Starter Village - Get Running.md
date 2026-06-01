# Chapter 1: Starter Village - Get Running

## Chapter Goal

Go from "I have heard of React Native" to "I can run an app."

## Unlocked Skills

- Create an Expo project
- Start the development server
- Use Expo Go
- Learn `View`, `Text`, `Image`, and `Pressable`
- Modify the screen and see hot updates

## Main Quest: ProfileCard

Build a personal profile card app.

Task checklist:

- [ ] Create `week-01-profile-card`
- [ ] Show an avatar
- [ ] Show name, role, and bio
- [ ] Show 3-5 skill tags
- [ ] Add contact buttons
- [ ] Show an alert when tapping a button

Recommended structure:

```text
Screen
  Avatar
  Name
  Bio
  SkillTags
  ContactButtons
```

## Practice Mobs

Exercise 1: Hello Screen

```tsx
import { View, Text } from 'react-native';

export default function App() {
  return (
    <View>
      <Text>Hello React Native</Text>
    </View>
  );
}
```

Exercise 2: Tap feedback

```tsx
import { Alert, Pressable, Text, View } from 'react-native';

export default function App() {
  return (
    <View>
      <Pressable onPress={() => Alert.alert('Clicked')}>
        <Text>Tap me</Text>
      </Pressable>
    </View>
  );
}
```

## Boss Fight

Boss: The project will not run.

Common moves:

- Check the Node version.
- Clear the cache and restart Expo.
- Make sure the phone and computer are on the same network.
- Use a simulator instead of a physical device for testing.

Common command:

```bash
npx expo start --clear
```

## Clear Conditions

- [ ] Can create an Expo project.
- [ ] Can open the app on a phone or simulator.
- [ ] Can explain why React Native does not have `div`.
- [ ] Can build a static profile card screen.

## Loot

Obsidian notes:

- [[What Is Expo]]
- [[React Native Basic Components]]
- [[Differences Between React Native and Web React]]

---

Parent: [[English/React Native Learning Guide]]
