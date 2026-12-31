# AstrBotDevs/astrbot-plugin-sdk

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/AstrBotDevs/astrbot-plugin-sdk) · 组织维护 · 中文 README

**为 AstrBot 开发 Python 插件的 SDK，把机器人能力扩展到聊天之外**

面向 AstrBot 平台的插件开发 SDK（技术预览版）：开发者用 Python 编写插件，通过 main.py 与 metadata.yaml 注册命令、消息匹配、会话等待、键值存储、模型对话、LLM 工具注册与 agent 运行等能力，并按 capability 声明权限。插件可本地运行（Core 自动创建虚拟环境）或以 WebSocket Runner 远程运行，共享 Runner 时多插件共用进程与事件循环。要求 Python 3.12+，配套文档、示例、类型检查与 PyPI 发布流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 @on.tool、ctx.models.chat()、ctx.agent.run_turn() 等接口接入 LLM 与 agent 能力
- 基于 metadata.yaml 的 capability 权限声明机制
- 本地 Runner 自动创建虚拟环境，支持本地/远程（WebSocket）两种运行方式
- 提供类型化示例、service protocols 离线测试与 Pyright/Ruff 检查流程

## 适用场景

- 为 AstrBot 编写自定义命令与消息响应插件
- 给 bot 的 agent 注册自定义工具
- 在自己的服务器上以远程 Runner 方式运行插件

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Take AstrBot beyond chat with Python.
> L61: |[Generate or stream a reply][chat]|`ctx.models.chat()`|`models.chat`|
> L64: |[Run a turn or create an agent][agents]|`ctx.agent.run_turn()`, `ctx.agent.create()`|`agent.run`|

## 星数曲线

```mermaid
xychart-beta
    title "AstrBotDevs/astrbot-plugin-sdk 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-28 19 → 2026-12-31 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `245110c2ebd4` · [字段定义](../../DATASET.md)*
