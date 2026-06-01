# Chapter 8：设备神殿 - 调用原生能力

## 章节目标

使用移动设备能力，让 App 不只是网页换壳。

## 解锁技能

- 权限申请
- 图片选择
- 相机
- 定位
- 通知
- 触觉反馈
- 文件系统

## 主线任务：CheckIn

做一个拍照定位打卡 App。

任务清单：

- [ ] 新建打卡
- [ ] 添加照片
- [ ] 获取当前位置
- [ ] 添加备注
- [ ] 保存历史记录
- [ ] 查看打卡详情
- [ ] 权限拒绝时给提示

数据模型：

```tsx
type CheckIn = {
  id: string;
  note: string;
  imageUri?: string;
  latitude?: number;
  longitude?: number;
  createdAt: number;
};
```

## 小怪练手

练习 1：请求相册权限。

练习 2：选择一张图片并显示。

练习 3：请求定位权限。

练习 4：失败时显示提示。

## Boss 战

Boss：权限被拒绝后功能崩了。

破解方式：

- 每次调用前检查权限状态。
- 用户拒绝时显示替代 UI。
- 不要假设一定能拿到图片或定位。
- iOS 和 Android 都要测试。

## 通关条件

- [ ] 至少接入图片和定位。
- [ ] 用户拒绝权限时 App 不崩溃。
- [ ] 打卡历史可以保存。
- [ ] 能描述权限申请流程。

## 掉落物

Obsidian 笔记：

- [[权限系统攻略]]
- [[Expo Image Picker]]
- [[Expo Location]]

---

上级：[[中文/React Native 学习攻略]]
