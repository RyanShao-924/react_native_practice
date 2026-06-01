# Chapter 6: Long List Arena - Fight Jank

## Chapter Goal

Master long-list rendering and avoid mobile performance disasters.

## Unlocked Skills

- `FlatList`
- `SectionList`
- `keyExtractor`
- `renderItem`
- `ListEmptyComponent`
- `RefreshControl`
- `React.memo`
- `useCallback`

## Main Quest: ContactList

Build a contacts list app.

Task checklist:

- [ ] Render 100 contacts
- [ ] Support search
- [ ] Support favorites
- [ ] Support pull-to-refresh
- [ ] Show a message for empty results
- [ ] Split list item components out

## Practice Mobs

Exercise 1: Render 20 items with `FlatList`.

Exercise 2: Add `ListEmptyComponent`.

Exercise 3: Add pull-to-refresh.

Exercise 4: Extract `renderItem` into a stable function.

## Boss Fight

Boss: List scrolling is janky.

How to beat it:

- Do not render large datasets with `ScrollView`.
- Keep keys stable.
- Split list items into smaller components.
- Control image sizes.
- Avoid creating many new objects and functions on every render.

## Clear Conditions

- [ ] Know the difference between `ScrollView` and `FlatList`.
- [ ] Can build a complete long-list screen.
- [ ] Can explain what `keyExtractor` is for.
- [ ] ContactList search and favorites work correctly.

## Loot

Obsidian notes:

- [[FlatList Guide]]
- [[Long List Performance]]
- [[When to Use React memo]]

---

Parent: [[English/React Native Learning Guide]]
