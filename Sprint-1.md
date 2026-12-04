# Sprint 1 执行计划

2026-12-03 · v1.0 · 周期 2026-12-07 ~ 12-18 · [Milestone: Sprint 1](https://github.com/JohnnyJiayin/Player/milestone/1)

> **✅ Sprint 1 已完成（2026-12-04）**：`sprint-1` 通过 [#60](https://github.com/JohnnyJiayin/Player/pull/60) 合进 `main`，合并提交 `229fba5`。Sprint 1 的 19 个 Issue 全部关闭，里程碑已关闭。代码已同步到[控制协议 v0.3](Protocol) 和 [PRD](PRD) v0.5。
>
> 需要人处理的事和后续工作转到 [Sprint 2](https://github.com/JohnnyJiayin/Player/milestone/2)：
>
> | Issue | 内容 |
> | --- | --- |
> | [#65](https://github.com/JohnnyJiayin/Player/issues/65) | 正式 Bundle ID、开启 Sign in with Apple、生成 APNs 密钥 |
> | [#66](https://github.com/JohnnyJiayin/Player/issues/66) | 后端部署到阿里云现有节点 |
> | [#67](https://github.com/JohnnyJiayin/Player/issues/67) | 接入阿里云短信服务 |
> | [#68](https://github.com/JohnnyJiayin/Player/issues/68) | 用户协议和隐私政策正文 |
> | [#69](https://github.com/JohnnyJiayin/Player/issues/69) | BLE 真机测试（等样机） |
> | [#70](https://github.com/JohnnyJiayin/Player/issues/70) | 硬件方剩余问题：音量 0 是否无声、LO 下能否调音量、串口拆分合并、Q10–Q12 |
> | [#71](https://github.com/JohnnyJiayin/Player/issues/71)、[#73](https://github.com/JohnnyJiayin/Player/issues/73) | 推送方案评估（阿里云移动推送 EMAS） |
> | [#72](https://github.com/JohnnyJiayin/Player/issues/72) | ICP 备案和 App 备案 |
> | [#74](https://github.com/JohnnyJiayin/Player/issues/74) | BLE 设备识别兜底：找不到系统已连接设备时后台扫描 FORMS |
> | [#20](https://github.com/JohnnyJiayin/Player/issues/20) | 硬件方评审协议并定稿 |
>
> 下面是 Sprint 1 开始时的执行计划，保留原样作记录（第 2 节的“现状”是 2026-12-03 的情况）。

本页写给执行 Sprint 1 的开发者（含 AI 编程助手）。照着第 5 节的工作包顺序做，每个工作包做完都要满足第 1 节的完成标准。遇到本页没写到的情况，按第 4 节处理，不要自己猜。

## 1. Sprint 目标与完成标准

**目标**：后端能跑起来；用户能用手机号登录并和管理员收发文字消息；设备端做好不依赖硬件的部分（本地历史设备、未连接引导、BLE 基础层）。

每个 Issue 做完必须满足：

- [ ] 代码合进 `sprint-1` 分支，PR 里写明对应的 Issue
- [ ] `flutter analyze` 不新增 warning 或 error（现有 17 条 info 都是 `package:flutter/material.dart` 弃用提示，本 Sprint 不处理）
- [ ] `flutter test` 全部通过（现有 68 个测试，不允许删测试来让它通过）
- [ ] 后端 `pytest` 全部通过，`ruff check` 无报错
- [ ] 新代码有测试：后端每个接口至少覆盖成功和主要失败情况；App 的 Service / ViewModel 有单元测试，新页面有 widget 测试
- [ ] 不配置后端地址时，App 仍能用 Mock 完整运行（见 3.2）

## 2. 现状（2026-12-03）

| 部分 | 状态 |
| --- | --- |
| App 界面 | 已完成：控制主页、设备列表弹层、聊天页，全部接 Mock（`lib/services/mock_*.dart`） |
| 架构 | View → ViewModel（ChangeNotifier）→ Service 抽象类；`lib/main.dart` 是唯一创建具体实现的地方 |
| 控制协议 | 协议 v0.2 已写（[控制协议 v0.2](Protocol)），待硬件方确认剩余问题；App 端已实现在 `lib/protocol/`，含模拟设备 `SimulatedDsp` 和测试。**以协议 v0.2 和 PRD v0.2 为准**，代码待同步 |
| 后端 | 没有 |
| 平台工程 | `ios/`、`android/` 已在仓库里；iOS 13+、Android 8.0（API 26）+；包名还是 `com.example.bt_remote` |
| 工具链 | Flutter 3.50.1、Python 3.12+、Docker |

已和硬件方确认（Wiki 的 PRD 可能还没同步，以这里为准）：

- Q2：~~每个增益档位各记一个音量，切档后音量变成该档上次的音量~~ → 12-04 硬件方书面答复改为“增益和音量独立”，见[硬件对接记录](https://github.com/JohnnyJiayin/Player/wiki/Hardware-Integration)
- Q4：~~硬件 16 级，App 音量直接用 0–16 级~~ → 12-04 硬件方确认硬件音量 0–64（按键每次跳 4），App 界面 0–100 换算，见[控制协议 v0.3](Protocol) 5.6 节
- Q6：设备有物理按键
- Q9：增益、音量、静音断电后保存

参考文档：[PRD](https://github.com/JohnnyJiayin/Player/wiki/PRD) · [账号与登录](https://github.com/JohnnyJiayin/Player/wiki/Account-and-Login) · [硬件对接记录](https://github.com/JohnnyJiayin/Player/wiki/Hardware-Integration) · 仓库 `README.md`

## 3. 已定的技术决定

下面这些已经定了，直接照做。要改的话先问项目负责人。

### 3.1 后端

| 项目 | 决定 |
| --- | --- |
| 位置 | 同一个仓库的 `server/` 目录 |
| 语言与框架 | Python 3.12+、FastAPI、Uvicorn |
| 数据库 | PostgreSQL 16；SQLAlchemy 2.0（async，asyncpg）；Alembic 管迁移 |
| 实时通道 | FastAPI 原生 WebSocket；单实例，连接表放内存（多实例以后再加 Redis） |
| 登录凭证 | 访问令牌：JWT（HS256），15 分钟；刷新令牌：随机串，30 天，库里只存哈希，每次刷新都换新的（旧的作废） |
| 配置 | 全部走环境变量（pydantic-settings）：`DATABASE_URL`、`JWT_SECRET`、`ENV`、`SMS_PROVIDER`、`APPLE_BUNDLE_ID` |
| 本地运行 | `server/docker-compose.yml` 起 Postgres + API；`server/README.md` 写清启动、迁移、测试、建管理员的命令 |
| 测试 | pytest + httpx AsyncClient，连 docker 里的 Postgres，不用 SQLite 代替 |
| 代码检查 | ruff |

### 3.2 App

| 项目 | 决定 |
| --- | --- |
| 新依赖 | `http`、`web_socket_channel`、`flutter_secure_storage`、`shared_preferences`、`sign_in_with_apple`、`crypto`、`uuid`、`flutter_blue_plus`、`app_settings`。别的依赖要加，在 PR 里说明理由 |
| 后端地址 | `--dart-define=API_BASE_URL=http://...`。**不传这个值时，登录和聊天都用 Mock**，所以现在的 `flutter run` 和 widget 测试不受影响 |
| 设备 | 本 Sprint 主程序仍用 `MockDeviceService`；BLE 层写好但不接进 `main.dart`（透传 UUID 已确认：Service FFE0，写 FFE2，通知 FFE1） |
| 架构约束 | ViewModel 和 View 只依赖抽象类；具体实现只在 `main.dart` 里创建；颜色只从 `lib/theme/app_theme.dart` 取；界面文字用中文 |
| 令牌存储 | `flutter_secure_storage`（iOS Keychain / Android Keystore），不存明文密码 |

## 4. 需要人来处理的事，以及卡住时怎么办

这些事 AI 做不了或不该替人决定。**不要停下来等**：按右列的做法继续，并在对应 Issue 里留言说明还差什么。

| 事项 | Issue | 谁 | 没有答案时的做法 |
| --- | --- | --- | --- |
| 硬件方剩余问题（Q10、Q11、Q12） | #2 | 项目负责人问硬件方 | 透传 UUID 已确认为 FFE0/FFE2/FFE1 |
| 短信服务商、费用 | #3 | 项目负责人 | 先做 `SmsSender` 接口和 `console` 实现（验证码打到日志）；`ENV=production` 时禁止用 `console` |
| 用户协议、隐私政策正文 | #3 | 项目负责人 | 做好协议查看页，正文用占位文字并标 TODO |
| 后端部署在哪里（Q15） | #3 | 项目负责人 | 只交付 docker-compose 和 Dockerfile，不做部署 |
| 管理员数量（Q14） | #3 | 项目负责人 | 先按“所有管理员共用一个会话列表、共用已读状态”设计 |
| Apple 开发者账号、正式 Bundle ID、开启 Sign in with Apple | — | 项目负责人 | 代码写完；后端校验用自己生成的 RSA 密钥测试；真机验证列进 PR 的“需要人工验证” |
| 协议 v0.2 发硬件方确认剩余问题 | #20 | 项目负责人 | 进行中 |
| 真机、蓝牙设备 | — | 项目负责人 | BLE 层只做到编译通过和单元测试；真机检查步骤写进 PR |

## 5. 工作包

按顺序做。WP6、WP7 不依赖后端，可以和 WP1–WP5 并行。

| 工作包 | Issue | 依赖 |
| --- | --- | --- |
| WP0 准备 | #1、#2 | — |
| WP1 后端骨架 | #4 | WP0 |
| WP2 账号后端 | #5、#6、#7 | WP1 |
| WP3 聊天后端 | #8 | WP2 |
| WP4 App 登录 | #9、#10、#11、#12、#13 | WP2（接口按第 6 节先写，Mock 可以先做） |
| WP5 App 聊天 | #14、#15、#16 | WP3、WP4 |
| WP6 设备本地功能 | #18、#19 | — |
| WP7 BLE 基础层 | #17 | — |

### WP0 准备

1. 从 `main` 拉出 `sprint-1` 分支并推到远程。
2. 在 #2 里勾掉 Q2、Q4、Q6、Q9，并在评论里写上答复（见第 2 节）。
3. 在 #1 里评论：草案已完成（附 Claude Docs 链接），App 端实现见 `lib/protocol/`，评审在 #20 跟进。#1 留给项目负责人关闭。

### WP1 后端骨架（#4）

- `server/` 目录：`app/`（main、config、db、models、routers、services）、`alembic/`、`tests/`、`Dockerfile`、`docker-compose.yml`、`pyproject.toml`、`README.md`
- 健康检查 `GET /healthz`
- 统一错误格式（第 6.1 节）
- GitHub Actions：一个 workflow 跑 `flutter analyze` + `flutter test`，一个跑 `ruff` + `pytest`（用 Postgres service container）
- HTTPS 由部署时的反向代理负责，代码里不处理证书；README 写明生产环境必须走 HTTPS / WSS（N-05）

验收：`docker compose up` 后 `/healthz` 返回 200；CI 两个 workflow 都是绿的。

### WP2 账号后端（#5、#6、#7）

**数据表**

| 表 | 字段 |
| --- | --- |
| `users` | id（UUID）、phone（唯一，可空）、apple_sub（唯一，可空）、role（`user` / `admin`）、display_name、created_at |
| `refresh_tokens` | id、user_id、token_hash、expires_at、revoked_at、created_at |
| `sms_codes` | id、phone、code_hash、expires_at、attempts、created_at |

**规则**

- 手机号只收中国大陆 11 位（`^1[3-9]\d{9}$`），存 11 位原样
- 验证码 6 位数字，5 分钟有效，最多输错 5 次
- 同一手机号 60 秒内只能发一次，每天最多 10 次；同一 IP 每小时最多 20 次
- 新手机号、新 Apple 账号首次登录自动注册，角色为 `user`
- 管理员不开放注册：命令行 `python -m app.cli create-admin --phone 13800000000 --name 客服`
- Apple 登录：从 `https://appleid.apple.com/auth/keys` 取公钥（缓存），校验 RS256 签名、`iss = https://appleid.apple.com`、`aud = APPLE_BUNDLE_ID`、未过期、`nonce` 等于 App 传来的原始 nonce 的 SHA-256；用 `sub` 找账号
- 访问令牌里带 `sub`（用户 id）和 `role`

验收：第 6.2 节账号相关接口全部实现并有测试，包括限流、验证码过期、输错次数、刷新令牌换新后旧的失效、Apple 令牌伪造 / 过期 / aud 不对。

#6 写完后**不要关闭**：在 Issue 里留言说明“只剩接入真实短信服务商”。#7 同理，留言说明“需要用正式 Bundle ID 真机验证”。

### WP3 聊天后端（#8）

**数据表**

| 表 | 字段 |
| --- | --- |
| `conversations` | id、user_id（唯一，每个用户一个）、last_message_at、user_last_read_id、admin_last_read_id、created_at |
| `messages` | id（bigserial，用作排序和分页游标）、conversation_id、sender_id、sender_role、client_msg_id（UUID）、type（本 Sprint 只有 `text`）、text、created_at；`(sender_id, client_msg_id)` 唯一 |

**规则**

- 用户第一次打开聊天时创建会话（U-01）
- 权限只在后端判断：普通用户只能读写自己的会话，别人的会话返回 404；管理员能读写所有会话
- 发消息按 `client_msg_id` 去重：同一条重发不会出现两条（失败重发、断线重连都依赖这一点）
- 文字 1–2000 字，去掉首尾空白后不能为空
- 未读数：普通用户看的是会话里 id 大于 `user_last_read_id` 的管理员消息数；管理员反过来
- 新消息写库后，通过 WebSocket 推给会话双方（该用户的所有连接 + 所有在线管理员）
- 管理员会话列表接口（M-01）属于 Sprint 2，本 Sprint 不做；但管理员读写任意会话的权限要做好并测试

验收：第 6.2 节聊天接口和第 6.3 节 WebSocket 全部实现并有测试；两个客户端连着时，一方发的消息另一方 2 秒内收到（写成测试）。

### WP4 App 登录（#9–#13）

**新增的抽象和实现**

- `AuthService`（抽象）：当前用户、登录状态 Stream、`sendSmsCode`、`loginWithSms`、`loginWithApple`、`logout`；失败抛带中文提示的异常
- `ApiAuthService`：调第 6.2 节接口；令牌存 `flutter_secure_storage`
- `MockAuthService`：任意合法手机号 + 验证码 `123456` 登录成功；可以指定初始为已登录（给测试用）
- `ApiClient`：自动带访问令牌；收到 401 时刷新一次再重试，多个请求同时 401 只刷新一次；刷新失败就变成未登录（L-05）
- `AuthViewModel`

**页面与流程**

- L-01：打开 App 直接进控制主页，不弹登录页。点聊天图标时，已登录就进聊天页；未登录就进登录页，登录成功后用 `pushReplacement` 进聊天页。未登录时主页聊天图标不显示红点
- L-02：登录页按 [账号与登录](https://github.com/JohnnyJiayin/Player/wiki/Account-and-Login) 第 4 节：Logo、手机号、验证码 + 获取按钮（60 秒倒计时）、登录按钮。手机号不合法时获取按钮不可点
- L-03：“通过 Apple 登录”按钮只在 iOS 显示（用 `defaultTargetPlatform` 判断，方便测试）；用 `sign_in_with_apple`，带 nonce
- L-04：底部勾选“我已阅读并同意《用户协议》和《隐私政策》”；没勾就点登录或 Apple 登录时提示先勾选；两个协议点开是协议查看页（正文占位）
- L-05：重开 App 时从安全存储读令牌恢复登录；只有刷新失败才回到未登录，并且只在下次进聊天时才要求登录
- 退出登录（L-06）和注销（L-07）是 Sprint 2，本 Sprint 不做界面，但 `AuthService.logout` 要有

验收：widget 测试覆盖：未登录点聊天 → 登录页；Mock 登录成功 → 聊天页；未勾协议时的提示；倒计时期间按钮不可点；iOS 显示 Apple 按钮、Android 不显示。`test/widget_test.dart` 里现有的聊天测试改成用“已登录”的 `MockAuthService`。

### WP5 App 聊天（#14–#16）

- `ChatService` 抽象类增加历史分页：`loadOlder()`、`hasMoreHistory`、`isLoadingHistory`
- `ApiChatService`：
    - 监听登录状态：登录后取 `/conversations/mine`、拉最近 30 条、连 WebSocket；退出后清空消息、未读数归零、断开连接
    - 发消息：本地先生成 `client_msg_id`，消息以“发送中”出现；接口成功变“已发送”，失败变“失败”；重发用同一个 `client_msg_id`
    - 消息在列表里的 key 用 `client_msg_id`，状态从发送中变成已发送时气泡不能闪
    - WebSocket 收到的消息如果是自己刚发的（`client_msg_id` 相同），只更新，不重复插入
    - 进入聊天页调已读接口；在聊天页里收到的新消息直接算已读（保持 `ChatViewModel` 现在的行为）
    - WebSocket 断开后按 1、2、4、8…最长 30 秒退避重连，重连后补拉断开期间的消息（N-04 的完整验收在 Sprint 2）
- 聊天页：上滑到顶时调 `loadOlder()`，顶部显示加载指示；没有更早的消息时不再请求
- `MockChatService` 也实现分页，保持现在的演示行为

验收：`ApiChatService` 用假的 HTTP / WebSocket 做单元测试（发送成功、失败重发不重复、WebSocket 回声去重、分页、退出清空）；手动用 docker 起后端 + 模拟器跑通“登录 → 发消息 → 用管理员令牌通过 curl 回复 → App 收到”，步骤写进 PR。

### WP6 设备本地功能（#18、#19）

- D-06：`DeviceHistoryStore`（抽象）+ `shared_preferences` 实现 + 内存实现。按系统设备标识记录（Android 为 MAC 地址，iOS 为外设 UUID）：名称、本地名称、最后使用时间。设备被选为当前设备且在线时更新记录。`MockDeviceService` 启动时从历史里补出离线设备。记录放在 Service 层，以后 BLE 版 `DeviceService` 直接复用
- D-07：没有在线设备时显示引导：
    - 一台设备都没有：主页控制区换成空状态，文字“请在系统蓝牙设置中连接设备”和“去设置”按钮
    - 有历史离线设备：主页照常显示最近使用的设备（离线、置灰），设备卡片上方加一条同样内容的提示条
    - 设备列表弹层里也显示这条提示
    - “去设置”：Android 打开系统蓝牙设置；iOS 不能直接跳蓝牙设置（私有 URL 会被拒审），打开本 App 的设置页
- `MockDeviceService` 构造参数可以指定设备列表，用来测试和演示空状态

验收：单元测试覆盖历史的读写、重启后保留（`SharedPreferences.setMockInitialValues`）；widget 测试覆盖两种无在线设备的界面。

### WP7 BLE 基础层（#17）

- `lib/ble/`：
    - `ble_uuids.dart`：透传 Service、RX、TX 的 UUID 使用协议常量里的 FFE0 / FFE2 / FFE1
    - 对 `flutter_blue_plus` 包一层薄接口（例如 `BleCentral`），方便在测试里替换
    - 蓝牙开关状态、权限申请
    - 取系统已连接的设备（`FlutterBluePlus.systemDevices`，iOS 需要按 Service UUID 过滤）
    - 连接、发现服务、先打开 TX 的 Notify、再允许写 RX（Write Without Response）
    - 连接 / 断开事件 Stream
    - `BleProtocolTransport implements ProtocolTransport`，交给现有的 `ProtocolClient` 用
- 平台配置：
    - iOS `Info.plist` 加 `NSBluetoothAlwaysUsageDescription`：“用于连接并控制您的播放器”
    - Android `AndroidManifest.xml`：API 31+ 用 `BLUETOOTH_CONNECT`（和 `BLUETOOTH_SCAN`，带 `neverForLocation`）；API 30 及以下用 `BLUETOOTH`、`BLUETOOTH_ADMIN`、`ACCESS_FINE_LOCATION`（`maxSdkVersion="30"`）
- 不接进 `main.dart`，设备识别（D-01）是 Sprint 2

验收：用假的 `BleCentral` 做单元测试（Notify 先于写入、断开后写入报错、收发数据经 `BleProtocolTransport` 能被 `ProtocolClient` 正确解析）；`flutter build apk --debug` 通过；有 Xcode 的话 `flutter build ios --debug --no-codesign` 通过。PR 里写真机检查步骤（nRF Connect 或开发板）。#17 写完后不关闭，留言“等新固件样机后真机验证（UUID 已确认）”。

## 6. 接口约定

App 和后端都按这一节实现，改动要同时改两边和本页。

### 6.1 通用

- 前缀 `/api/v1`；JSON；时间用 UTC ISO 8601
- 需要登录的接口带 `Authorization: Bearer <access_token>`；令牌无效或过期返回 401
- 错误统一格式：`{"error": {"code": "sms_rate_limited", "message": "发送太频繁，请稍后再试", "retry_after": 42}}`。`message` 是可以直接显示给用户的中文；`retry_after`（秒）只在限流时有

### 6.2 HTTP 接口

| 方法 | 路径 | 请求 | 成功 | 主要错误 |
| --- | --- | --- | --- | --- |
| POST | `/auth/sms/send` | `{phone}` | 204 | 400 `invalid_phone`；429 `sms_rate_limited` |
| POST | `/auth/sms/login` | `{phone, code}` | 200 登录结果 | 400 `invalid_code` / `code_expired`；429 `too_many_attempts` |
| POST | `/auth/apple/login` | `{identity_token, nonce, display_name?}` | 200 登录结果 | 401 `invalid_apple_token` |
| POST | `/auth/refresh` | `{refresh_token}` | 200 登录结果 | 401 `invalid_refresh_token` |
| POST | `/auth/logout` | `{refresh_token}` | 204 | — |
| GET | `/me` | — | 200 用户 | 401 |
| GET | `/conversations/mine` | — | 200 会话（没有就创建） | 403 `admin_has_no_own_conversation` |
| GET | `/conversations/{id}/messages` | `?before_id=&limit=`（默认 30，最大 50） | 200 `{messages, has_more}`，messages 从旧到新 | 404 |
| POST | `/conversations/{id}/messages` | `{client_msg_id, text}` | 201 消息；`client_msg_id` 重复时 200 返回已有那条 | 400 `invalid_text`；404 |
| POST | `/conversations/{id}/read` | `{last_read_message_id}` | 204 | 404 |

数据结构：

- 登录结果：`{access_token, refresh_token, expires_in, user}`
- 用户：`{id, role, display_name, phone_masked}`（手机号中间 4 位打码）
- 会话：`{id, user_id, unread_count, last_message_at}`（`unread_count` 是调用者自己的未读数）
- 消息：`{id, conversation_id, sender_id, sender_role, client_msg_id, type, text, created_at}`（`id` 用字符串传，避免 JS 精度问题）

### 6.3 WebSocket

- 地址：`/api/v1/ws?token=<access_token>`；令牌无效时用关闭码 4401 关闭，App 收到后先刷新令牌再连
- 服务端推送：
    - `{"type": "message.created", "message": {...}}`
    - `{"type": "unread.updated", "conversation_id": "...", "unread_count": 3}`
- 心跳：App 每 25 秒发 `{"type": "ping"}`，服务端回 `{"type": "pong"}`；服务端 60 秒没收到任何数据就断开
- 发消息只走 HTTP，WebSocket 只用来接收

## 7. 工作方式

- **分支**：每个工作包从 `sprint-1` 拉分支（如 `wp2-auth-backend`），做完开 PR 合回 `sprint-1`。CI 绿了就可以自己合并
- **最后**：所有工作包合进 `sprint-1` 后，开一个 `sprint-1` → `main` 的 PR，**不要自己合并**，交给项目负责人审
- **Issue**：PR 正文写 `Refs #N`。最后那个合进 `main` 的 PR 里，对完全做完的 Issue 写 `Closes #N`；有人工部分没做完的（#6、#7、#17）只写 `Refs #N`，并在 Issue 里留言说明还差什么
- **提交信息**：中文，一句话说清改了什么；结尾加 AI 署名行
- **不要做的事**：不改 `main` 的历史；不提交密钥（`.env` 进 `.gitignore`，提供 `.env.example`）；不改本页没要求的界面和功能；不为了让测试通过而删测试或放宽断言
- **文档**：根目录 `README.md` 补上后端和 `API_BASE_URL` 的用法；接口和本页第 6 节不一致时，以本页为准，确实要改的话同时改本页

## 8. 交付时的汇报

在 `sprint-1` → `main` 的 PR 正文里写：

1. 每个 Issue 的状态：完成 / 部分完成（还差什么）/ 没做（原因）
2. 和本页不一样的地方，以及为什么
3. 需要人工验证的清单（真机、Apple 登录、BLE、短信）
4. 发现的新问题或风险，建议放进哪个 Sprint
