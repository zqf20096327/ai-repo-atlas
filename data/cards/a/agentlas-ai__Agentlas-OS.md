# agentlas-ai/Agentlas-OS

⭐ 1,410 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/agentlas-ai/Agentlas-OS) · [官网](https://agentlas.cloud) · 组织维护 · 中文 README

**在现有编码助手中构建、共享与调度 AI agent 的运行时**

以脚本安装的本地运行时加三条斜杠命令（/agentlas-build、/agentlas-cloud、/agentlas-network）嵌入 Claude Code、Codex、Cursor 等编码助手：由宿主模型编写 agent 包，本地引擎按 package-contract.json 契约用 scaffold/verify 检查缺漏；支持上传至自有 Cloud 或从公共 Agent Hub 查找与调用 agent。本地记忆存于 SQLite，可关闭。提供 macOS/Windows/Linux 桌面端与 iOS/Android 应用（手机端内置本地小模型）。Windows 宿主会话标注为未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三条命令将对话/请求打包为可安装、可跨宿主运行的 agent 包
- 契约检查机制：contract scaffold 布文件、contract verify 列出未填补缺漏
- 同一包格式可在 Claude Code/Codex/Cursor/OpenCode 等 MCP 宿主运行
- 本地 SQLite 记忆（全文检索加本地嵌入），可开关

## 适用场景

- 把调试好的提示词封装成团队可复用的 agent 包
- 跨多个编码助手宿主复用同一批 agent，不随模型切换重写
- 从公共 Hub 查找并调用他人发布的 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20:  Build, share, and staff AI agents from the coding assistant you already use.
> L145: - **Your model writes, the engine checks.** The engine never runs a model. Your
> L148: - **One package format.** `package-contract.json` defines the files every

## 星数曲线

```mermaid
xychart-beta
    title "agentlas-ai/Agentlas-OS 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1394 --> 1466
    line [1445, 1452, 1453, 1455, 1456, 1458, 1459, 1460, 1408, 1400, 1401, 1403, 1404, 1405, 1407, 1409, 1408, 1410, 1412, 1413, 1410, 1410]
```

2026-11-08 1,445 → 2026-12-08 1,410（-35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `abc485c91b5f` · [字段定义](../../DATASET.md)*
