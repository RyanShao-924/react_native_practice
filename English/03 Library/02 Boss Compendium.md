# Boss Compendium

## Boss: Red Screen Error

Strategy:

- Read the first error first.
- Find your own file path.
- Do not be scared by the call stack.
- Check what you changed most recently first.

## Boss: Blank Screen

Strategy:

- Check whether the terminal reports errors.
- Check the phone console.
- Check the route entry.
- Check whether `null` is returned.

## Boss: Broken Layout

Strategy:

- Add background colors to containers.
- Start checking from the parent container.
- Check `flex: 1`.
- Check fixed width/height and content overflow.

## Boss: State Out of Sync

Strategy:

- Check whether the original object is mutated directly.
- Check whether state has a single source.
- Check whether async requests overwrite newer data.

## Boss: List Jank

Strategy:

- Switch to `FlatList`.
- Use stable keys.
- Split list items.
- Control image sizes.
- Optimize with memo.

## Boss: Permission Error

Strategy:

- Check permissions before calling.
- Show fallback UI after denial.
- Test on a physical device.
- Verify iOS and Android separately.

---

Parent: [[English/React Native Learning Guide]]
