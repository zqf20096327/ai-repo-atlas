# SabakiHQ/gtp

⭐ 19 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/SabakiHQ/gtp) · 个人维护

**Node.js 库：接入与控制 GTP 围棋引擎**

处理 GTP（Go Text Protocol）引擎的 Node.js 模块。提供 Controller/StreamController 类用于启动引擎进程并通过 stdin/stdout 收发命令与响应，Engine 类用于实现 GTP 引擎侧，ControllerStateTracker 用于跟踪与同步引擎状态（贴目、棋盘尺寸、落子历史等）。以 npm 包形式安装，Windows 下支持通过 .bat/.cmd 批处理文件启动引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Controller 类自动 spawn 引擎进程并经 stdin/stdout 通信
- StreamController 支持任意流通道并逐行订阅响应
- Engine 类可自定义命令处理器创建 GTP 引擎
- ControllerStateTracker 查询并将引擎同步到指定状态

## 适用场景

- 在 Node.js 应用中连接 Leela 等支持 GTP 的围棋引擎
- 为围棋前端实现引擎进程管理与命令收发
- 用 Engine 类把自研引擎包装成 GTP 协议接口

## 场景标签

 · 领域:棋类游戏/引擎接口

## 证据(README 行号)

> L3: A Node.js module for handling GTP engines.
> L165: Use this class to spawn GTP engine processes and control them over `stdin` and
> L372: Use this class to create a GTP engine using the communication channels of your

## 星数曲线

```mermaid
xychart-beta
    title "SabakiHQ/gtp 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ffddfcdcb72a` · [字段定义](../../DATASET.md)*
