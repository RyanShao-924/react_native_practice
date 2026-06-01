# Chapter 5: Remote Data Harbor - Connect to the Real World

## Chapter Goal

Learn to request APIs and handle all remote data states.

## Unlocked Skills

- `fetch`
- API wrappers
- TypeScript interface types
- loading
- error
- empty
- retry
- TanStack Query

## Main Quest: RepoBrowser

Build a GitHub repository browser app.

Task checklist:

- [ ] Enter a GitHub username
- [ ] Query user repositories
- [ ] Display the repository list
- [ ] Tap to open repository details
- [ ] Handle loading
- [ ] Handle an invalid username
- [ ] Handle empty repositories

Recommended service layer:

```text
src/
  services/
    github.ts
  types/
    github.ts
```

Example:

```tsx
export async function fetchUserRepos(username: string) {
  const response = await fetch(`https://api.github.com/users/${username}/repos`);

  if (!response.ok) {
    throw new Error('Failed to load repos');
  }

  return response.json();
}
```

## Practice Mobs

Exercise 1: Request a fixed endpoint.

Exercise 2: Manually create a loading state.

Exercise 3: Show error copy when the request fails.

Exercise 4: Extract API functions out of the screen.

## Boss Fight

Boss: The screen stays loading forever or the error is hard to understand.

How to beat it:

- Print the request URL.
- Print the HTTP status.
- Open the endpoint directly in a browser.
- Check `response.ok`.
- Build separate UI for error states.

## Clear Conditions

- [ ] Can complete one real API request.
- [ ] Can handle success, failure, and empty data.
- [ ] API logic is not mixed into UI.
- [ ] API return values have types.

## Loot

Obsidian notes:

- [[fetch Guide]]
- [[Remote Data States]]
- [[TanStack Query Basics]]

---

Parent: [[English/React Native Learning Guide]]
