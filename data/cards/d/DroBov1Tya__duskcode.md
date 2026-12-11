# DroBov1Tya/duskcode

⭐ 8 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/DroBov1Tya/duskcode) · [官网](https://drobov1tya.github.io/duskcode/) · 个人维护

**开源 Rust 编码 agent：桌面/终端/浏览器多端接入任意模型**

以 Rust 编写的开源编码 agent，采用单一核心加瘦客户端架构：桌面应用、终端 TUI 与浏览器客户端通过共享协议读写同一批本地存储的聊天线程。支持 Anthropic、Google、任意 OpenAI 兼容服务器与本地模型（Ollama/LM Studio/vLLM），聊天记录存于本机 SQLite，无需账号。提供 MAIN/ORCHESTRATOR/PLAN/TEAM 多种 agent 模式、子代理与仲裁者、技能与 MCP 服务器加载、来自签名商店的沙箱插件、任务列表与上下文压缩等长任务机制，并集成 Git 操作与通过 GitHub CLI 的 PR 流程。预 1.0，发布版覆盖 macOS arm64 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单核心多客户端：桌面、终端、浏览器共享同一协议与聊天线程
- 模型可插拔：Anthropic、Google、OpenAI 兼容服务器、Ollama/LM Studio/vLLM 本地模型
- TEAM 模式下 agent 作为项目负责人规划并调度多角色子代理
- 插件经签名商店安装并在沙箱中运行，不接触 API 密钥

## 适用场景

- 在终端、桌面或浏览器中跨设备继续同一段编码会话
- 用本地模型离线处理项目内的代码阅读与修改任务
- 让 agent 以 TEAM 模式拆解目标并调度多个子代理执行
- 在 Changes 页面完成暂存、提交、分支与 PR 创建等 Git 操作

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: An open-source coding agent in Rust. Open the same chats from the desktop app, terminal,
> L33: - **Choice of model.** Anthropic, Google, any OpenAI-compatible server, local
> L75: - **Modes**: MAIN for direct work, ORCHESTRATOR to delegate, PLAN to plan first, and

## 星数曲线

```mermaid
xychart-beta
    title "DroBov1Tya/duskcode 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-10 8 → 2026-12-11 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `820c493d9af7` · [字段定义](../../DATASET.md)*
