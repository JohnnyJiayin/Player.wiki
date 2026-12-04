# 播放器遥控 App

播放器（首个型号：Forms）的蓝牙遥控 App，附带售后聊天功能。

## 文档

- [需求文档（PRD）](PRD)
- [账号与登录](Account-and-Login)
- [Sprint 计划](Sprint-Plan)
  - [Sprint 1 执行计划](Sprint-1)
- [硬件对接记录](Hardware-Integration)

## 当前状态（2026-12-02）

- 需求文档 v0.1 已完成，待确认问题见 PRD 第 8 节
- 硬件方已确认：QCC5125 蓝牙模块只做透传，指令由 DSP 执行；控制协议由我们起草
- 下一步：起草 BLE 控制协议；开工售后聊天和 App 界面
- 2026-12-04：硬件方评审完协议 v0.1，控制协议和 PRD 已改到 v0.2（透传 UUID FFE0/FFE2/FFE1；LO 和增益 L/M/H 二选一；增益和音量独立；音量 0–16 级；取消电量功能；没有序列号，改用系统设备标识），详见[硬件对接记录](Hardware-Integration)
