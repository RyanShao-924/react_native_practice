# Chapter 7: Save System - Local Storage

## Chapter Goal

Give the app the ability to recover after being closed.

## Unlocked Skills

- AsyncStorage
- SecureStore
- SQLite concepts
- MMKV concepts
- storage service wrapper
- local data versioning

## Main Quest: OfflineNotes

Upgrade MiniNotes so notes are persisted.

Task checklist:

- [ ] Load notes when the app starts
- [ ] Save after creating
- [ ] Save after editing
- [ ] Save after deleting
- [ ] Search notes
- [ ] Pin notes
- [ ] Provide a fallback when loading fails

Recommended wrapper:

```tsx
export async function loadNotes(): Promise<Note[]> {
  // read notes
}

export async function saveNotes(notes: Note[]) {
  // save notes
}
```

## Practice Mobs

Exercise 1: Save a string.

Exercise 2: Save an object.

Exercise 3: Save an array.

Exercise 4: Handle JSON parse failures.

## Boss Fight

Boss: Data is saved, but what is read back is wrong.

How to beat it:

- Define the storage format clearly.
- Read and write through the same service.
- Add try/catch.
- Add default values for data.
- Do not put sensitive tokens into regular storage.

## Clear Conditions

- [ ] Data remains after closing the app.
- [ ] Storage logic is extracted from UI.
- [ ] Can explain the difference between AsyncStorage and SecureStore.
- [ ] OfflineNotes can be used as a daily utility.

## Loot

Obsidian notes:

- [[Choosing Local Storage]]
- [[AsyncStorage Guide]]
- [[Offline First]]

---

Parent: [[English/React Native Learning Guide]]
