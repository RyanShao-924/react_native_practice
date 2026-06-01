# Chapter 4：路由城镇 - 多页面冒险

## 章节目标

掌握 App 页面组织方式，做一个多页面笔记 App。

## 解锁技能

- Expo Router
- Stack
- Tabs
- 动态路由
- 页面参数
- 页面职责拆分

## 主线任务：MiniNotes

做一个本地内存版笔记 App。

任务清单：

- [ ] 笔记列表页
- [ ] 笔记详情页
- [ ] 新建笔记页
- [ ] 编辑笔记页
- [ ] 设置页
- [ ] 从列表跳到详情
- [ ] 从详情进入编辑

推荐路由：

```text
app/
  _layout.tsx
  index.tsx
  notes/
    [id].tsx
  editor.tsx
  settings.tsx
```

数据模型：

```tsx
type Note = {
  id: string;
  title: string;
  content: string;
  updatedAt: number;
};
```

## 小怪练手

练习 1：两个页面之间跳转。

练习 2：带参数跳转。

练习 3：读取路由参数。

练习 4：底部 Tab。

## Boss 战

Boss：页面之间数据怎么传。

破解方式：

- 简单 id 用路由参数。
- 复杂数据放全局状态或本地存储。
- 不要把整个大对象塞进路由参数。

## 通关条件

- [ ] App 至少有 4 个页面。
- [ ] 可以从列表页进入详情页。
- [ ] 可以读取动态路由 id。
- [ ] 页面职责清晰。

## 掉落物

Obsidian 笔记：

- [[Expo Router 攻略]]
- [[Stack 和 Tabs]]
- [[路由参数]]

---

上级：[[中文/React Native 学习攻略]]
