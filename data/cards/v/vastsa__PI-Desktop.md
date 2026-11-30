# vastsa/PI-Desktop

⭐ 8,343 · TypeScript · LGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/vastsa/PI-Desktop) · [官网](https://www.aiuo.net) · 组织维护 · 中文 README

**给开发者的本地优先 AI agent 桌面工作区**

基于 Electron + Rust host core + pi Agent Harness 的桌面应用，将项目、agent 会话、模型与插件整合进一个持久化工作区。提供 Agent/Plan/Goal 三种工作方式、Subagents 与 Worker Session 两级多 agent 委派编排、会话持久化与 diff 审查。模型可配置 OpenAI、Anthropic、OpenAI 兼容 API、Ollama、LM Studio 等后端，每个会话可独立切换模型。数据默认本地存储，API 凭据存于系统钥匙串；特权操作经权限层批准。提供 macOS/Windows/Linux 安装包，也可从源码运行（Node.js >=22.19、pnpm、Rust）。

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

- 插件系统：面板、浮动部件、Agent 工具、Skill、MCP Server、后台服务等多种扩展类型，支持 .piplug 包与市场分发
- 多 agent 编排：Subagents 与可检查、可复用的 Worker Session
- 模型无关：支持云模型、本地模型、自定义网关与会话内切换
- LAN WebUI 可从手机/平板浏览器继续同一工作，仅限局域网 HTTP

## 适用场景

- 在一个持久桌面环境里管理多个项目的 AI 编码会话
- 用多个 agent 并行分工完成复杂开发任务
- 通过插件把工作区扩展为语音助手、DevOps 控制台等形态
- 在局域网内用手机浏览器继续桌面上的会话

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### A modular desktop workspace for AI agents
> L269:  Connect your own provider, gateway, or local model
> L408: > **Pi provides the Agent Engine. PI-Desktop builds the persistent desktop workspace, sessions, permissions, plugi

## 星数曲线

```mermaid
xychart-beta
    title "vastsa/PI-Desktop 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 7107 --> 8455
    line [7374, 7440, 7483, 7533, 7557, 7573, 7219, 7784, 7889, 7919, 7945, 7963, 7979, 7997, 8020, 8049, 8066, 8083, 8111, 8117, 8148, 8168, 8222, 8252, 8282, 8317, 8343]
```

2026-10-28 7,374 → 2026-11-30 8,343（+969）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `741eb6404c2c` · [字段定义](../../DATASET.md)*
