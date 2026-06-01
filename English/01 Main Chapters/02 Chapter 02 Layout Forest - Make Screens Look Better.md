# Chapter 2: Layout Forest - Make Screens Look Better

## Chapter Goal

Master React Native styling and Flexbox to build stable mobile layouts.

## Unlocked Skills

- `StyleSheet.create`
- Flexbox
- spacing, border radius, shadows, colors
- Safe Area
- responsive layout

## Main Quest: WeatherHome

Build a weather home UI.

Task checklist:

- [ ] Show city and date at the top
- [ ] Show current temperature and weather in the middle
- [ ] Show a future forecast list
- [ ] Show humidity, wind speed, and air quality
- [ ] Support scrolling
- [ ] Avoid overflow on small screens

Recommended structure:

```text
SafeAreaView
  ScrollView
    Header
    CurrentWeather
    ForecastList
    MetricsGrid
```

## Practice Mobs

Exercise 1: Three buttons in one row.

Goal:

- Use `flexDirection: 'row'`
- Use `gap`
- Use `flex: 1`

Exercise 2: Auto-wrapping tags.

Goal:

- Use `flexWrap: 'wrap'`
- Control spacing between tags

Exercise 3: Two-column cards.

Goal:

- Each card takes roughly half the width
- Works across different screen widths

## Boss Fight

Boss: The layout is completely different from what you imagined.

How to beat it:

- Add background colors to containers first so you can see their boundaries.
- Adjust layout from the outside in.
- First check whether the parent container has `flex: 1`.
- Distinguish the main axis from the cross axis.

## Clear Conditions

- [ ] Can clearly explain `justifyContent` and `alignItems`.
- [ ] Can build row, column, and grid-style layouts.
- [ ] Can handle safe areas.
- [ ] WeatherHome screen looks complete.

## Loot

Obsidian notes:

- [[React Native Flexbox Guide]]
- [[Safe Area Guide]]
- [[StyleSheet Habits]]

---

Parent: [[English/React Native Learning Guide]]
