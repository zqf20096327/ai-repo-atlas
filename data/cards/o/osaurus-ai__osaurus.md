# osaurus-ai/osaurus

⭐ 8,271 · Swift · MIT · 推送 2026-12-06 · [GitHub](https://github.com/osaurus-ai/osaurus) · [官网](https://osaurus.ai) · 组织维护

**macOS 本地 AI 助手运行环境：记忆、技能与代理留在本机**

Swift 编写的 macOS 开源代理应用：以 Orchestrator 统一入口分配任务给多个代理（Planner/Courier/Keeper/Scout/Builder），支持自定义代理、多步工作流、定时自动化、分层记忆、隔离沙箱代码执行、浏览器与 macOS 控制、原生 Apple 应用工具、多渠道收发消息。模型可换：本地 MLX 模型、Apple Foundation Models、多家云服务或 Osaurus Cloud。需 macOS 15.5+ 与 Apple Silicon，沙箱与 Apple 模型需 macOS 26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行时提供 OpenAI/Anthropic/Responses/Ollama 兼容端点（端口 1337）
- MCP 双向：既是 MCP server 也可作为 client 连接远程 MCP
- 本地 MLX 模型与云模型可互换，代理/记忆/工具保留
- 云发送前的端上隐私过滤器替换敏感信息

## 适用场景

- 在 Mac 上离线运行带记忆与工具的 AI 代理
- 让代理操作日历、邮件、笔记等 Apple 原生应用
- 给已有客户端提供本地兼容 API 端点
- 定时或经 webhook 自动执行工作流

## 场景标签

`AI 助手` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L6:  Agents, memory, tools, and identity that live on your Mac. Built purely in Swift. Fully offline. Open source.
> L39: Osaurus keeps it on your Mac. Your agents, memory, tools, and keys live locally, work fully offline with local mode
> L43: You talk to one assistant, the **Orchestrator**. Ask in your own words and it decides how to handle the request:

## 星数曲线

```mermaid
xychart-beta
    title "osaurus-ai/osaurus 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 8057 --> 8290
    line [8076, 8147, 8157, 8160, 8161, 8162, 8166, 8168, 8173, 8180, 8184, 8188, 8189, 8192, 8205, 8203, 8210, 8213, 8216, 8218, 8223, 8233, 8243, 8244, 8248, 8262, 8271]
```

2026-11-07 8,076 → 2026-12-07 8,271（+195）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3499347ed51c` · [字段定义](../../DATASET.md)*
