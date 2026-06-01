# Chapter 9: Identity Gate - Login and Auth

## Chapter Goal

Enter real product development: login, tokens, and protected screens.

## Unlocked Skills

- login flow
- token storage
- auth context
- protected routes
- React Hook Form
- Zod
- environment variables

## Main Quest: AuthTasks

Build a task management app with login.

Task checklist:

- [ ] Login screen
- [ ] Registration screen
- [ ] Task list screen
- [ ] Profile screen
- [ ] Log out
- [ ] Unauthenticated users cannot enter the task screen
- [ ] Login state remains after refresh

## Practice Mobs

Exercise 1: Write a mock login API.

Exercise 2: Save the token.

Exercise 3: Create an auth context.

Exercise 4: form validation.

## Boss Fight

Boss: Login state is messy.

How to beat it:

- Use a single source for auth state.
- Put token reads and writes in a service.
- Screens only care whether the user is logged in.
- Clear token and user info on logout.
- Restore the session before entering the main screens at startup.

## Clear Conditions

- [ ] Login and logout flows are complete.
- [ ] Login state remains after refreshing the app.
- [ ] Forms have validation.
- [ ] Protected screens cannot be accessed by unauthenticated users.

## Loot

Obsidian notes:

- [[Login Flow Guide]]
- [[Token Storage]]
- [[protected routes]]

---

Parent: [[English/React Native Learning Guide]]
