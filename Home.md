# 播放器遥控 App

播放器（首个型号：Forms）的蓝牙遥控 App，附带售后聊天功能。

## 文档

- [需求文档（PRD）](PRD)
- [BLE 控制协议 v0.4](Protocol)
- [账号与登录](Account-and-Login)
- [Sprint 计划](Sprint-Plan)
  - [Sprint 1 执行计划](Sprint-1)
- [硬件对接记录](Hardware-Integration)

## 当前状态（2026-12-04）

- **Sprint 1 完成**：账号登录、售后聊天、设备本地功能、BLE 基础层已合进 `main`（合并提交 `229fba5`），代码已同步到协议 v0.3、PRD v0.5。见 [Sprint 1](Sprint-1)
- 已确认：透传 UUID FFE0/FFE2/FFE1；增益 L/M/H 三档，LO 为独立输出模式；音量硬件 0–64（App 界面 0–100 换算）；没有电量百分比，只上报低电量状态；工作模式 USB / 蓝牙；LO 为独立字段（协议 v0.4，2026-12-06）；没有序列号，也没有固件版本号；iPhone 能在系统蓝牙设置里连接 Forms
- **下一步：[Sprint 2](https://github.com/JohnnyJiayin/Player/milestone/2)**：硬件定稿（剩余问题见[硬件对接记录](Hardware-Integration)“待补充”）、样机到后真机联调、上线准备（Bundle ID、部署、备案、短信、协议正文、推送方案）
