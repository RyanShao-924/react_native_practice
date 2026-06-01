# Chapter 3：状态洞穴 - 让页面动起来

## 章节目标

从静态页面进入交互世界，掌握输入、状态和列表更新。

## 解锁技能

- `useState`
- 数组状态更新
- `TextInput`
- 表单校验
- 键盘处理
- empty / error / loading 状态

## 主线任务：HabitTodo

做一个习惯 / Todo App。

任务清单：

- [ ] 输入任务
- [ ] 新增任务
- [ ] 勾选完成
- [ ] 删除任务
- [ ] 筛选全部 / 未完成 / 已完成
- [ ] 显示完成统计
- [ ] 输入为空时不能提交

数据模型：

```tsx
type Todo = {
  id: string;
  title: string;
  completed: boolean;
  createdAt: number;
};
```

## 小怪练手

练习 1：计数器。

练习 2：输入框实时预览。

练习 3：数组新增和删除。

练习 4：按钮禁用状态。

## Boss 战

Boss：状态更新后页面没有按预期变化。

破解方式：

- 不要直接修改原数组。
- 使用 `setTodos(current => next)`。
- 给列表项稳定的 `id`。
- 不要用数组 index 当核心业务 id。

错误示例：

```tsx
todos.push(newTodo);
setTodos(todos);
```

正确方向：

```tsx
setTodos((current) => [...current, newTodo]);
```

## 通关条件

- [ ] 能独立完成增删改查里的增删改状态。
- [ ] 能处理输入为空。
- [ ] 能写出不可变数组更新。
- [ ] HabitTodo 可以连续使用 5 分钟不报错。

## 掉落物

Obsidian 笔记：

- [[useState 攻略]]
- [[React Native 表单攻略]]
- [[不可变更新]]

---

上级：[[中文/React Native 学习攻略]]
