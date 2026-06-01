# Chapter 5：远程数据港口 - 连接真实世界

## 章节目标

学会请求 API，处理远程数据的各种状态。

## 解锁技能

- `fetch`
- API 封装
- TypeScript 接口类型
- loading
- error
- empty
- retry
- TanStack Query

## 主线任务：RepoBrowser

做一个 GitHub 仓库浏览 App。

任务清单：

- [ ] 输入 GitHub 用户名
- [ ] 查询用户仓库
- [ ] 展示仓库列表
- [ ] 点击进入仓库详情
- [ ] 处理 loading
- [ ] 处理错误用户名
- [ ] 处理空仓库

推荐服务层：

```text
src/
  services/
    github.ts
  types/
    github.ts
```

示例：

```tsx
export async function fetchUserRepos(username: string) {
  const response = await fetch(`https://api.github.com/users/${username}/repos`);

  if (!response.ok) {
    throw new Error('Failed to load repos');
  }

  return response.json();
}
```

## 小怪练手

练习 1：请求固定接口。

练习 2：手动制造 loading。

练习 3：请求失败时显示错误文案。

练习 4：把 API 函数从页面中抽出去。

## Boss 战

Boss：页面一直 loading 或报错看不懂。

破解方式：

- 打印请求 URL。
- 打印 HTTP status。
- 用浏览器直接打开接口。
- 给 `response.ok` 做判断。
- 给错误状态单独写 UI。

## 通关条件

- [ ] 能完成一次真实 API 请求。
- [ ] 能处理成功、失败、空数据。
- [ ] API 逻辑不和 UI 混在一起。
- [ ] 接口返回值有类型。

## 掉落物

Obsidian 笔记：

- [[fetch 攻略]]
- [[远程数据状态]]
- [[TanStack Query 入门]]

---

上级：[[中文/React Native 学习攻略]]
