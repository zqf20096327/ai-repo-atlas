# vastsa/PI-Desktop

⭐ 8,846 · TypeScript · LGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/vastsa/PI-Desktop) · [官网](https://www.aiuo.net) · 组织维护

**给 AI coding agent 的本地优先桌面工作区，支持插件与多模型**

基于 Electron + Rust 核心的跨平台桌面应用，为 AI 编码 agent 提供持久化、独立于 IDE/终端的工作区。内置 Agent、PTC（批量工具调用）、Plan、Goal 四种模式，支持 Subagents 委派与 Worker Session 并行编排；工作流通过插件系统扩展（命令、面板、悬浮组件、MCP 服务器、后台服务等），插件以 .piplug 分发或经市场安装。数据默认本地存储，无强制账号，凭据存 OS Keychain；提供移动 App 与局域网/HTTPS 反代 WebUI 访问。macOS/Windows/Linux 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent/PTC/Plan/Goal 四种内置运行模式
- Subagents 与 Session Orchestrator 两级任务委派
- 插件系统可扩展 agent 工具与桌面 UI，含市场分发
- 本地优先：数据本地存储、无强制账号与中继

## 适用场景

- 把编码 agent 放进独立的桌面工作区管理项目与会话
- 通过多个 Worker Session 并行拆分复杂开发任务
- 在同一工作流内切换云端/本地模型
- 从手机或浏览器接续桌面上的 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: ### A modular desktop workspace for AI agents
> L320: **OpenAI · Anthropic · OpenAI-Compatible APIs · Custom Gateways · Ollama · LM Studio · Local Models**
> L349: PI-Desktop does not require you to move your development environment into our cloud.

## 星数曲线

```mermaid
xychart-beta
    title "vastsa/PI-Desktop 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8343 --> 8879
    line [8387, 8409, 8431, 8446, 8457, 8473, 8513, 8534, 8550, 8559, 8565, 8583, 8593, 8618, 8632, 8646, 8658, 8673, 8692, 8720, 8730, 8741, 8761, 8774, 8824, 8835, 8835]
```

2026-12-03 8,387 → 2027-01-02 8,835（+448）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9e2eca5cec63` · [字段定义](../../DATASET.md)*
