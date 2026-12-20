# chetto1983/Aura

⭐ 37 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/chetto1983/Aura) · 个人维护

**自托管多用户 AI agent 平台：时序图记忆+定时任务+MCP 工具**

Go 编写的自托管多用户 agent：单一二进制承载运行时、CLI、Telegram 网关与内嵌 Web cockpit，每用户独立记忆库与沙箱。功能含流式 agent 循环、延迟加载工具与 MCP 服务器接入、ArcadeDB 时序图记忆、文档检索与引用、定时唤醒任务、每身份 runc 沙箱、Studio 图像/视频生成及日历邮件/WhatsApp/SearXNG 集成。以 Docker Compose appliance 分发，目标主机需 Docker（4 核/14 GiB RAM/20 GiB 磁盘），工作站需 Node.js 22.13+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ArcadeDB 图记忆：事实、来源与有效期窗口，检索路径带证据
- 一个 task 工具（at/every/cron）实现提醒与 agent_job 定时唤醒
- 通过挂载 MCP 服务器扩展工具，tool_search 按需加载 schema
- 多用户隔离：每身份独立 ArcadeDB 库、TOTP 登录与管理审计

## 适用场景

- 在自己主机上运行多用户 AI agent，数据不外流（本地推理时）
- 让 agent 记住事实并自动安排提醒与定时任务
- 通过 Telegram/WhatsApp/Web 多渠道与 agent 交互
- 接入 MCP 服务器扩展 agent 的工具能力

## 场景标签

`Agent 记忆` `AI 助手` `视频生成` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L21: Aura is a self-hosted, multi-user AI agent. Its Go binary hosts the runtime, tools,
> L27: The model is chosen in the cockpit settings: OpenRouter (the default route), a
> L32: > **Hardware:** a mini PC with 16 GB of RAM is enough. The default stack measured

## 星数曲线

```mermaid
xychart-beta
    title "chetto1983/Aura 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 34 --> 38
    line [36, 37, 35, 36, 37, 37]
```

2026-11-21 36 → 2026-12-20 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f4782da3e8bd` · [字段定义](../../DATASET.md)*
