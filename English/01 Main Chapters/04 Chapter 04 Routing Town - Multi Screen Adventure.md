# Chapter 4: Routing Town - Multi-Screen Adventure

## Chapter Goal

Master app screen organization by building a multi-screen notes app.

## Unlocked Skills

- Expo Router
- Stack
- Tabs
- dynamic routes
- screen params
- screen responsibility splitting

## Main Quest: MiniNotes

Build an in-memory local notes app.

Task checklist:

- [ ] Notes list screen
- [ ] Note detail screen
- [ ] New note screen
- [ ] Edit note screen
- [ ] Settings screen
- [ ] Navigate from list to detail
- [ ] Navigate from detail to edit

Recommended routes:

```text
app/
  _layout.tsx
  index.tsx
  notes/
    [id].tsx
  editor.tsx
  settings.tsx
```

Data model:

```tsx
type Note = {
  id: string;
  title: string;
  content: string;
  updatedAt: number;
};
```

## Practice Mobs

Exercise 1: Navigate between two screens.

Exercise 2: Navigate with params.

Exercise 3: Read route params.

Exercise 4: Bottom tabs.

## Boss Fight

Boss: How should data be passed between screens?

How to beat it:

- Use route params for simple ids.
- Put complex data in global state or local storage.
- Do not stuff an entire large object into route params.

## Clear Conditions

- [ ] The app has at least 4 screens.
- [ ] Can enter the detail screen from the list screen.
- [ ] Can read a dynamic route id.
- [ ] Screen responsibilities are clear.

## Loot

Obsidian notes:

- [[Expo Router Guide]]
- [[Stack and Tabs]]
- [[Route Params]]

---

Parent: [[English/React Native Learning Guide]]
