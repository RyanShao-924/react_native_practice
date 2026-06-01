# Chapter 6：长列表试炼场 - 对抗卡顿

## 章节目标

掌握长列表渲染，避免移动端性能灾难。

## 解锁技能

- `FlatList`
- `SectionList`
- `keyExtractor`
- `renderItem`
- `ListEmptyComponent`
- `RefreshControl`
- `React.memo`
- `useCallback`

## 主线任务：ContactList

做一个联系人列表 App。

任务清单：

- [ ] 渲染 100 个联系人
- [ ] 支持搜索
- [ ] 支持收藏
- [ ] 支持下拉刷新
- [ ] 空结果时显示提示
- [ ] 列表项组件独立拆分

## 小怪练手

练习 1：用 `FlatList` 渲染 20 条数据。

练习 2：添加 `ListEmptyComponent`。

练习 3：添加下拉刷新。

练习 4：把 `renderItem` 抽成稳定函数。

## Boss 战

Boss：列表滚动卡顿。

破解方式：

- 不用 `ScrollView` 渲染大量数据。
- 保证 key 稳定。
- 列表项拆小。
- 图片控制尺寸。
- 避免每次渲染创建大量新对象和新函数。

## 通关条件

- [ ] 知道 `ScrollView` 和 `FlatList` 的区别。
- [ ] 能写一个完整长列表页面。
- [ ] 能解释 `keyExtractor` 的意义。
- [ ] ContactList 搜索和收藏正常。

## 掉落物

Obsidian 笔记：

- [[FlatList 攻略]]
- [[长列表性能]]
- [[React memo 使用时机]]

---

上级：[[中文/React Native 学习攻略]]
