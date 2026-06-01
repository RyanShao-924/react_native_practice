# Chapter 1：新手村 - 跑起来

## 章节目标

从“我听说过 React Native”变成“我能跑起来一个 App”。

## 解锁技能

- 创建 Expo 项目
- 启动开发服务器
- 使用 Expo Go
- 认识 `View`、`Text`、`Image`、`Pressable`
- 修改页面并看到热更新

## 主线任务：ProfileCard

做一个个人名片 App。

任务清单：

- [ ] 创建 `week-01-profile-card`
- [ ] 显示头像
- [ ] 显示姓名、职业、简介
- [ ] 显示 3-5 个技能标签
- [ ] 添加联系方式按钮
- [ ] 点击按钮弹出提示

推荐结构：

```text
Screen
  Avatar
  Name
  Bio
  SkillTags
  ContactButtons
```

## 小怪练手

练习 1：Hello Screen

```tsx
import { View, Text } from 'react-native';

export default function App() {
  return (
    <View>
      <Text>Hello React Native</Text>
    </View>
  );
}
```

练习 2：点击反馈

```tsx
import { Alert, Pressable, Text, View } from 'react-native';

export default function App() {
  return (
    <View>
      <Pressable onPress={() => Alert.alert('Clicked')}>
        <Text>Tap me</Text>
      </Pressable>
    </View>
  );
}
```

## Boss 战

Boss：项目跑不起来。

常见技能：

- 检查 Node 版本。
- 删除缓存重启 Expo。
- 确认手机和电脑在同一网络。
- 用模拟器替代真机测试。

常见命令：

```bash
npx expo start --clear
```

## 通关条件

- [ ] 能创建 Expo 项目。
- [ ] 能在手机或模拟器打开 App。
- [ ] 能解释为什么 React Native 没有 `div`。
- [ ] 能做一个静态个人名片页面。

## 掉落物

Obsidian 笔记：

- [[Expo 是什么]]
- [[React Native 基础组件]]
- [[React Native 和 Web React 的区别]]

---

上级：[[中文/React Native 学习攻略]]
