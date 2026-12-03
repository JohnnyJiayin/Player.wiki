# Sprint 计划

2026-12-03 · v0.1 · 每个 Sprint 两周，对应 GitHub 的 Milestone。

## 排期思路

- **聊天和账号不依赖硬件**，放在 Sprint 1 先做，后端同步开工。
- **控制协议是关键路径**：Sprint 1 起草并把硬件方问题问清楚，Sprint 2 定稿并实现。
- **固件未就绪前用 BLE 设备模拟器开发**，Sprint 3 再用新固件样机联调。
- **风险**：新固件和样机时间（Q11）未定。如果 Sprint 3 开始时样机还没到，联调和性能验证顺延，其余工作不受影响。

## Sprint 1（2026-12-07 ~ 12-18）

详细执行计划见 [Sprint 1 执行计划](Sprint-1)。

协议起草与硬件确认；后端搭建；登录 + 用户端聊天；BLE 基础层。聊天不依赖硬件，先做。

| # | Issue | 优先级 | 模块 |
| --- | --- | --- | --- |
| [#1](https://github.com/JohnnyJiayin/Player/issues/1) | [协议] 起草 App ↔ DSP 控制协议 v0.1 | P0 | protocol |
| [#2](https://github.com/JohnnyJiayin/Player/issues/2) | [待确认] 硬件方问题 Q2–Q12 | P0 | protocol |
| [#3](https://github.com/JohnnyJiayin/Player/issues/3) | [待确认] 项目方问题 Q1、Q14、Q15 及账号相关 | P0 |  |
| [#4](https://github.com/JohnnyJiayin/Player/issues/4) | [后端] 技术选型、项目搭建与部署环境 | P0 | backend |
| [#5](https://github.com/JohnnyJiayin/Player/issues/5) | [后端] 账号数据模型与登录凭证 | P0 | backend, account |
| [#6](https://github.com/JohnnyJiayin/Player/issues/6) | [后端] 短信验证码服务 | P0 | backend, account |
| [#7](https://github.com/JohnnyJiayin/Player/issues/7) | [后端] Apple 登录校验 | P0 | backend, account |
| [#8](https://github.com/JohnnyJiayin/Player/issues/8) | [后端] 会话与消息 API + WebSocket 实时通道 | P0 | backend, chat |
| [#9](https://github.com/JohnnyJiayin/Player/issues/9) | L-01 按需登录流程 | P0 | account |
| [#10](https://github.com/JohnnyJiayin/Player/issues/10) | L-02 手机号验证码登录 | P0 | account |
| [#11](https://github.com/JohnnyJiayin/Player/issues/11) | L-03 Apple 登录（iOS） | P0 | account |
| [#12](https://github.com/JohnnyJiayin/Player/issues/12) | L-04 同意用户协议和隐私政策 | P0 | account |
| [#13](https://github.com/JohnnyJiayin/Player/issues/13) | L-05 保持登录 | P0 | account |
| [#14](https://github.com/JohnnyJiayin/Player/issues/14) | U-01 用户发起咨询 | P0 | chat |
| [#15](https://github.com/JohnnyJiayin/Player/issues/15) | U-02 收发文字消息 | P0 | chat |
| [#16](https://github.com/JohnnyJiayin/Player/issues/16) | U-03 查看历史消息 | P0 | chat |
| [#17](https://github.com/JohnnyJiayin/Player/issues/17) | [BLE] 基础层：接入 BLE 库、权限申请、获取系统已连接设备 | P0 | device |
| [#18](https://github.com/JohnnyJiayin/Player/issues/18) | D-06 本地记住历史设备 | P0 | device |
| [#19](https://github.com/JohnnyJiayin/Player/issues/19) | D-07 未连接设备时的引导 | P1 | device |

## Sprint 2（2026-12-21 ~ 2027-01-01）

协议定稿与实现；用设备模拟器开发设备识别与控制；管理员端；账号补全。

| # | Issue | 优先级 | 模块 |
| --- | --- | --- | --- |
| [#20](https://github.com/JohnnyJiayin/Player/issues/20) | [协议] 硬件方评审协议并定稿 | P0 | protocol |
| [#21](https://github.com/JohnnyJiayin/Player/issues/21) | [协议] 帧编解码实现与单元测试 | P0 | protocol |
| [#22](https://github.com/JohnnyJiayin/Player/issues/22) | [协议] BLE 设备模拟器（固件就绪前联调用） | P0 | protocol |
| [#23](https://github.com/JohnnyJiayin/Player/issues/23) | D-01 识别已连接的我方设备 | P0 | device |
| [#24](https://github.com/JohnnyJiayin/Player/issues/24) | D-02 显示连接状态 | P0 | device |
| [#25](https://github.com/JohnnyJiayin/Player/issues/25) | D-03 显示电量 | P0 | device |
| [#26](https://github.com/JohnnyJiayin/Player/issues/26) | D-04 主页显示最近使用的设备 | P0 | device |
| [#27](https://github.com/JohnnyJiayin/Player/issues/27) | D-05 多设备切换 | P0 | device |
| [#28](https://github.com/JohnnyJiayin/Player/issues/28) | D-08 旧固件提示与 USB 升级引导 | P0 | device |
| [#29](https://github.com/JohnnyJiayin/Player/issues/29) | C-01 读取当前状态 | P0 | control |
| [#30](https://github.com/JohnnyJiayin/Player/issues/30) | C-02 切换增益档位 | P0 | control |
| [#31](https://github.com/JohnnyJiayin/Player/issues/31) | C-03 调节音量 | P0 | control |
| [#32](https://github.com/JohnnyJiayin/Player/issues/32) | C-04 静音开关 | P0 | control |
| [#33](https://github.com/JohnnyJiayin/Player/issues/33) | C-06 指令失败处理 | P0 | control |
| [#34](https://github.com/JohnnyJiayin/Player/issues/34) | C-07 离线时禁止控制 | P0 | control |
| [#35](https://github.com/JohnnyJiayin/Player/issues/35) | M-01 管理员会话列表 | P0 | chat |
| [#36](https://github.com/JohnnyJiayin/Player/issues/36) | M-02 管理员回复 | P0 | chat |
| [#37](https://github.com/JohnnyJiayin/Player/issues/37) | M-03 未读提醒 | P0 | chat |
| [#38](https://github.com/JohnnyJiayin/Player/issues/38) | L-06 退出登录 | P0 | account |
| [#39](https://github.com/JohnnyJiayin/Player/issues/39) | L-07 注销账号 | P0 | account, backend |
| [#40](https://github.com/JohnnyJiayin/Player/issues/40) | L-08 角色区分 | P0 | account |
| [#41](https://github.com/JohnnyJiayin/Player/issues/41) | N-04 聊天断线重连与失败不丢消息 | P0 | chat |

## Sprint 3（2027-01-04 ~ 01-15）

新固件样机真机联调；P1 功能；回归测试与上架准备。

| # | Issue | 优先级 | 模块 |
| --- | --- | --- | --- |
| [#42](https://github.com/JohnnyJiayin/Player/issues/42) | [联调] 新固件样机真机联调 | P0 | protocol, control |
| [#43](https://github.com/JohnnyJiayin/Player/issues/43) | N-01 / N-02 / N-03 控制性能、状态一致与断线恢复验证 | P0 | control, release |
| [#44](https://github.com/JohnnyJiayin/Player/issues/44) | C-05 设备端变化同步 | P1 | control |
| [#45](https://github.com/JohnnyJiayin/Player/issues/45) | U-04 新消息推送 | P1 | chat, backend |
| [#46](https://github.com/JohnnyJiayin/Player/issues/46) | L-09 推送标识绑定账号 | P1 | account, backend |
| [#47](https://github.com/JohnnyJiayin/Player/issues/47) | U-05 发送图片 | P1 | chat, backend |
| [#48](https://github.com/JohnnyJiayin/Player/issues/48) | U-06 自动附带设备信息 | P1 | chat |
| [#49](https://github.com/JohnnyJiayin/Player/issues/49) | [上架] 测试回归与应用商店提交准备 | P0 | release |

## Backlog（P2）（不排期）

以后再做。

| # | Issue | 优先级 | 模块 |
| --- | --- | --- | --- |
| [#50](https://github.com/JohnnyJiayin/Player/issues/50) | D-09 删除历史设备 | P2 | device |
| [#51](https://github.com/JohnnyJiayin/Player/issues/51) | M-04 搜索会话 | P2 | chat |
| [#52](https://github.com/JohnnyJiayin/Player/issues/52) | L-10 微信登录 | P2 | account |
