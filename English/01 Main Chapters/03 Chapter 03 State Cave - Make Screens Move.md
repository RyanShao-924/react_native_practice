# Chapter 3: State Cave - Make Screens Move

## Chapter Goal

Move from static screens into interaction: inputs, state, and list updates.

## Unlocked Skills

- `useState`
- array state updates
- `TextInput`
- form validation
- keyboard handling
- empty / error / loading states

## Main Quest: HabitTodo

Build a habit / todo app.

Task checklist:

- [ ] Enter a task
- [ ] Add a task
- [ ] Mark as completed
- [ ] Delete a task
- [ ] Filter all / incomplete / completed
- [ ] Show completion statistics
- [ ] Prevent submission when input is empty

Data model:

```tsx
type Todo = {
  id: string;
  title: string;
  completed: boolean;
  createdAt: number;
};
```

## Practice Mobs

Exercise 1: Counter.

Exercise 2: Live input preview.

Exercise 3: Add and delete array items.

Exercise 4: Disabled button state.

## Boss Fight

Boss: The screen does not change as expected after a state update.

How to beat it:

- Do not mutate the original array directly.
- Use `setTodos(current => next)`.
- Give list items stable `id`s.
- Do not use the array index as a core business id.

Wrong example:

```tsx
todos.push(newTodo);
setTodos(todos);
```

Right direction:

```tsx
setTodos((current) => [...current, newTodo]);
```

## Clear Conditions

- [ ] Can independently handle create, delete, and update state operations.
- [ ] Can handle empty input.
- [ ] Can write immutable array updates.
- [ ] HabitTodo can be used for 5 minutes without errors.

## Loot

Obsidian notes:

- [[useState Guide]]
- [[React Native Forms Guide]]
- [[Immutable Updates]]

---

Parent: [[English/React Native Learning Guide]]
