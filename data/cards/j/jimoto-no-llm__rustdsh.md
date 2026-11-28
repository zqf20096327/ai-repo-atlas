# jimoto-no-llm/rustdsh

⭐ 110 · JavaScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/jimoto-no-llm/rustdsh) · [官网](https://jimoto-no-llm.github.io/rustdsh/) · 组织维护

**本地 LLM agent 推理进程的 Rust 微编排器与启动器**

rdsh 以 Rust 实现的微编排器，为本地 LLM agent 管理与隔离推理进程，聚合网页搜索、会话管理、工具/进程隔离、模型路由护栏、凭据处理与插件供给等运维面。通过可替换适配层委托上游 DeepSeek Harness（dsh），非原生子命令原样透传，声称与现有脚本即插即用；模型路由支持 OpenAI 兼容端点与本地推理（Ollama/llama.cpp）。原生工具（token 估算、代码搜索、doctor 诊断）不经 Node.js 直接运行；会话与 agent 运行仍需上游 DSH 运行时。面向使用本地 LLM agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可替换适配层委托上游 dsh，非原子命令 100% 透传
- 原生 Rust 工具（tokens/prune/search/doctor）无需启动 Node.js
- 模型路由支持 OpenAI 兼容端点与 Ollama/llama.cpp 本地推理
- 凭据共享（rdsh auth）只盘点不显示值，复制需显式选择

## 适用场景

- 为本地 DeepSeek Harness agent 提供更快启动与进程隔离
- 在不改动现有脚本的情况下接入 rdsh 启动器
- 离线快速估算 token、搜索代码、做安装健康诊断
- 在多个 CLI 之间导入/共享 OAuth 与 API key 凭据

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L3: # rdsh — a Rust micro-orchestrator that manages and isolates the inference processes of local LLM agents
> L18: `rdsh` is a Rust micro-orchestrator for local LLM agents: it bundles the operational surface — web search, session 
> L20: The delegated harness sits behind a swappable adapter layer; the bundled DeepSeek Harness (`dsh`) adapter delegates

## 星数曲线

```mermaid
xychart-beta
    title "jimoto-no-llm/rustdsh 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-26", "2026-11-28"]
    y-axis "stars" 99 --> 111
    line [100, 105, 106, 108, 107, 108, 110, 110]
```

2026-11-02 100 → 2026-11-28 110（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `63a848195007` · [字段定义](../../DATASET.md)*
