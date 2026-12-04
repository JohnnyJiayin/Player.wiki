# 播放器遥控 App

播放器（首个型号：Forms）的蓝牙遥控 App，附带售后聊天功能。

## 文档

- [需求文档（PRD）](PRD)
- [BLE 控制协议 v0.2](Protocol)
- [账号与登录](Account-and-Login)
- [Sprint 计划](Sprint-Plan)
  - [Sprint 1 执行计划](Sprint-1)
- [硬件对接记录](Hardware-Integration)

## 当前状态（2026-12-04）

- 协议 v0.2、PRD v0.2 已按硬件方评审回复更新
- 已确认：透传 UUID FFE0/FFE2/FFE1；增益 L/M/H 三档，LO 为独立输出模式；音量 16 级；没有电量检测；没有序列号
- 下一步：代码同步到协议 v0.2；继续问硬件方剩余问题（见[硬件对接记录](Hardware-Integration)“待补充”）
