# Chapter 7：存档系统 - 本地存储

## 章节目标

让 App 具备“关闭后还能恢复”的能力。

## 解锁技能

- AsyncStorage
- SecureStore
- SQLite 概念
- MMKV 概念
- storage service 封装
- 本地数据版本

## 主线任务：OfflineNotes

升级 MiniNotes，让笔记持久化。

任务清单：

- [ ] App 启动时读取笔记
- [ ] 新建后保存
- [ ] 编辑后保存
- [ ] 删除后保存
- [ ] 搜索笔记
- [ ] 置顶笔记
- [ ] 读取失败有兜底

推荐封装：

```tsx
export async function loadNotes(): Promise<Note[]> {
  // read notes
}

export async function saveNotes(notes: Note[]) {
  // save notes
}
```

## 小怪练手

练习 1：保存一个字符串。

练习 2：保存一个对象。

练习 3：保存一个数组。

练习 4：处理 JSON parse 失败。

## Boss 战

Boss：数据存了，但读出来是错的。

破解方式：

- 明确存储格式。
- 读写都经过同一个 service。
- 加 try/catch。
- 给数据加默认值。
- 不要把敏感 token 放进普通 storage。

## 通关条件

- [ ] 关闭 App 后数据还在。
- [ ] 存储逻辑从 UI 中抽离。
- [ ] 能说明 AsyncStorage 和 SecureStore 的区别。
- [ ] OfflineNotes 可以作为日常小工具使用。

## 掉落物

Obsidian 笔记：

- [[本地存储选型]]
- [[AsyncStorage 攻略]]
- [[离线优先]]

---

上级：[[中文/React Native 学习攻略]]
