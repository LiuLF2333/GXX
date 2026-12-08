# GXX 游戏项目源码

本仓库包含一套以 Delphi 编写的 Windows 多人在线游戏项目源码，以及配套组件和示例工程。`Source/` 中有游戏客户端、M2 游戏逻辑引擎和多个独立服务程序，分别承担账号登录、角色选择、游戏连接、数据管理、服务控制和日志处理等职责。

## 服务端与客户端功能

| 模块 | 工程入口 | 当前源码体现的功能 |
| --- | --- | --- |
| 游戏客户端 | [`Client.dpr`](Source/Client-HGE/Client.dpr) | 组织登录界面、地图场景、玩家与其他角色对象，处理地图绘制、角色表现、魔法效果、音效、游戏资源读取和客户端配置。源码引用 HGE 绘图单元及 WIL、WIS、UIB、PAK、WZL 等资源读取单元。 |
| 客户端界面工具 | [`GuiEdit.dpr`](Source/Client-HGE/DxComponent/GuiEdit.dpr) | 独立的客户端界面编辑工具工程。 |
| 登录服务 | [`LoginSrv.dpr`](Source/LoginSrv/LoginSrv.dpr) | 提供账号查询、创建、资料修改、启用和解锁等管理接口，并处理登录会话。账号数据层包含 SQLite 与 MySQL 实现；源码还包含快捷登录、短信和实名信息相关的请求处理代码。 |
| 登录网关 | [`LoginGate.dpr`](Source/LoginGate/LoginGate.dpr) | 承担登录阶段的网络接入与转发，使用 IOCP、AcceptEx、会话管理、线程池和发送队列，并提供 IP 过滤、数据包规则配置和日志功能。 |
| 角色选择网关 | [`SelGate.dpr`](Source/SelGate/SelGate.dpr) | 为角色选择阶段提供网络接入与消息转发，包含 IOCP、连接会话、网关配置、IP 过滤、数据包规则及运行日志界面。 |
| 角色数据服务器 | [`DBServer.dpr`](Source/DBServer/DBServer.dpr) | 处理角色列表和角色数据管理，包含角色创建、查询、编辑、删除/恢复相关流程、排行及网关路由配置。角色数据层提供 SQLite 与 MySQL 实现。 |
| 游戏连接网关 | [`RunGate.dpr`](Source/RunGate/RunGate.dpr) | 管理玩家客户端与游戏服务端之间的连接和消息转发，带有消息/安全过滤、IP 管理、客户端报文日志、连接与操作间隔设置，以及网关插件接口。目录中还提供客户端插件和网关插件示例工程。 |
| M2 游戏引擎 | [`M2Server.dpr`](Source/M2Engine/M2Server.dpr) | 运行游戏世界逻辑，源码模块涵盖地图、玩家、英雄、怪物、NPC、寻路、战斗、魔法、物品、行会、城堡、事件和 NPC 命令等。另有仓库、拍卖、玩家商店等数据模块。 |
| 游戏中心 | [`GameCenter.dpr`](Source/GameCenter/GameCenter.dpr) | 提供引擎和相关服务的配置、启动、停止与运行状态管理界面，并包含角色数据库配置、数据备份以及 Paradox/BDE 数据转 SQLite 的工具。 |
| 日志服务器 | [`LogDataServer.dpr`](Source/LogDataServer/LogDataServer.dpr) | 接收和保存运行日志，提供日志浏览、筛选、导出、远程查询配置和日志文件搜索。搜索任务通过线程池执行。 |

## 数据与扩展

- 登录服务和角色数据服务均包含 SQLite、MySQL 数据后端。M2 引擎也提供游戏数据、仓库、拍卖和玩家商店等模块的 SQLite/MySQL 实现。旧数据工具还保留 Paradox/BDE 相关处理代码。
- M2 引擎的插件接口覆盖引擎生命周期、玩家和游戏对象处理、NPC 条件/动作命令、脚本文件读取与解密等扩展点。`RunGate` 也有单独的网关插件接口。
- M2 引擎包含 Lua 封装、事件与角色对象绑定代码。当前源码中的 `LUA_SCRIPT` 编译开关为 `0`，相关 Lua 集成受此开关控制。`Component/pLua/` 中提供 Pascal/Lua 绑定源码和示例。
- `Source/Common/` 存放多个工程共用的协议和数据定义、加解密、编码、哈希及基础工具代码。

## 仓库目录

```text
Component/        Delphi 组件、第三方库源码及示例
Source/
  Client-HGE/     游戏客户端与界面工具
  Common/         公共代码和基础工具
  DBServer/       角色数据及路由管理
  GameCenter/     服务控制、数据库维护和备份
  LogDataServer/  日志接收、检索和查询
  LoginGate/      登录阶段网络网关
  LoginSrv/       登录服务和账号数据层
  M2Engine/       游戏逻辑引擎
  RunGate/        游戏连接网关
  SelGate/        角色选择网关
```

`Component/` 包含 SQLite、MySQL、网络、界面控件、Lua、图形及其他历史 Delphi 组件，同时保留了组件示例和旧版工程文件。各工程实际依赖应以其源码和项目配置为准。

## 构建与验证

仓库包含多个 Delphi `.dpr` 工程入口和 `.dproj` 配置，没有统一的根目录构建脚本。各程序的编译选项、目标平台和第三方依赖需要分别检查。源码与工程配置的静态盘点不能替代实际编译、运行和兼容性验证。

客户端项目配置引用 `HGE FOR DELPHI7`、`qrencode` 和 `dspack2.3.4` 等目录，这些目录当前不在仓库中。`Source/RunGate/RunGate_LEG.dproj` 引用的 `RunGate_LEG.dpr` 也未包含在当前源码中。部分历史 Delphi 源码使用本地代码页，编辑时需保留原文件编码。
