# Chapter 2：布局森林 - 页面变好看

## 章节目标

掌握 React Native 的样式和 Flexbox，做出稳定的移动端布局。

## 解锁技能

- `StyleSheet.create`
- Flexbox
- 间距、圆角、阴影、颜色
- Safe Area
- 响应式布局

## 主线任务：WeatherHome

做一个天气首页 UI。

任务清单：

- [ ] 顶部显示城市和日期
- [ ] 中间显示当前温度和天气
- [ ] 显示未来天气列表
- [ ] 显示湿度、风速、空气质量
- [ ] 页面支持滚动
- [ ] 小屏幕不溢出

推荐结构：

```text
SafeAreaView
  ScrollView
    Header
    CurrentWeather
    ForecastList
    MetricsGrid
```

## 小怪练手

练习 1：一行三个按钮。

目标：

- 使用 `flexDirection: 'row'`
- 使用 `gap`
- 使用 `flex: 1`

练习 2：自动换行标签。

目标：

- 使用 `flexWrap: 'wrap'`
- 控制标签间距

练习 3：两列卡片。

目标：

- 每个卡片占接近一半宽度
- 不同屏幕宽度都能显示

## Boss 战

Boss：布局和想象中完全不一样。

破解方式：

- 先给容器加背景色，看清楚范围。
- 从外到内调布局。
- 优先检查父容器有没有 `flex: 1`。
- 分清主轴和交叉轴。

## 通关条件

- [ ] 能说清楚 `justifyContent` 和 `alignItems`。
- [ ] 能搭出横向、纵向、网格三种布局。
- [ ] 能处理安全区域。
- [ ] WeatherHome 页面视觉完整。

## 掉落物

Obsidian 笔记：

- [[React Native Flexbox 攻略]]
- [[Safe Area 攻略]]
- [[StyleSheet 使用习惯]]

---

上级：[[中文/React Native 学习攻略]]
