# Chapter 12：最终章 - 打包与发布

## 章节目标

把一个 Demo 整理成可打包、可展示、可发布测试的版本。

## 解锁技能

- App icon
- Splash screen
- app config
- EAS Build
- preview build
- 环境配置
- 发布检查清单
- 新架构概念

## 主线任务：ReleaseReady

选择一个已有项目打包，推荐 `CheckIn` 或 `MiniNotes`。

任务清单：

- [ ] 清理无用代码
- [ ] 设置 App 名称
- [ ] 设置 icon
- [ ] 设置 splash screen
- [ ] 配置权限说明
- [ ] 配置 EAS
- [ ] 打出 Android preview 包
- [ ] 写发布检查清单

## 小怪练手

练习 1：修改 App 名称。

练习 2：配置 icon。

练习 3：配置 splash。

练习 4：创建 `eas.json`。

## Boss 战

Boss：构建失败。

破解方式：

- 先读第一条失败原因。
- 检查 Expo SDK 版本。
- 检查依赖是否兼容。
- 检查权限配置。
- 本地先确保 `npx expo start` 没问题。

## 通关条件

- [ ] App 本地运行稳定。
- [ ] 有 icon 和 splash。
- [ ] 完成一次 preview build，或记录明确失败原因。
- [ ] 有发布检查清单。
- [ ] 能解释 Expo managed workflow 和 bare workflow。

## 掉落物

Obsidian 笔记：

- [[EAS Build 攻略]]
- [[发布检查清单]]
- [[React Native 新架构概念]]

---

上级：[[中文/React Native 学习攻略]]
