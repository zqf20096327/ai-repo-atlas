# sehoon787/my-codex

⭐ 32 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/sehoon787/my-codex) · [官网](https://sehoon787.github.io/my-codex/) · 个人维护

**为 Codex CLI 装配多代理编排、技能与 MCP 服务器的 harness**

面向 OpenAI Codex CLI 的一键安装代理装配器（harness）：安装脚本部署 Boss 元编排器、19 个核心代理（另有 17 个可选 AI 专家代理包）与 110 条技能条目（默认 core 配置仅向 Codex 暴露 30 条，可按 lane/profile 扩展），并注册 3 类 MCP 服务器（Serena、Headroom、托管型 context7/exa/grep.app）。Boss 在会话启动时通过 hook 构建能力注册表，经意图分类→能力匹配→spawn_agent 委派→独立验证四阶段路由任务。通过 curl 安装脚本或 git clone 安装，提供 AI 代理自行安装的指引文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Boss 元编排器：发现→意图分类→能力匹配→spawn_agent 委派→失败重试验证
- 会话启动时自动构建能力注册表（含本仓库未安装的代理与技能）
- 123 技能按 profile/lane 管理，默认 core 仅暴露 30 条以规避 Codex 技能描述截断
- 可选安装 Serena、Headroom、codeburn 三个伴生工具，Windows 下修补 npm shim

## 适用场景

- 为 Codex CLI 快速装配一套多代理编排与专家代理
- 让主会话按任务类型自动委派给 executor/planner/security-reviewer 等专家
- 用 MCP 集成符号级代码检索、上下文压缩与文档/网页检索

## 场景标签

`多智能体` `编码 Agent` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L13: **All-in-one agent harness for Codex CLI.**
> L16: Boss discovers every agent, skill, and MCP tool at runtime,
> L92: Boss is the meta-orchestrator at the core of my-codex. It never writes code — it discovers, classifies, matches, de

## 星数曲线

```mermaid
xychart-beta
    title "sehoon787/my-codex 星数(近 7 点)"
    x-axis ["2026-11-13", "2026-11-19", "2026-11-23", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 31, 32, 32]
```

2026-11-13 29 → 2026-12-12 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `f1ea871ed912` · [字段定义](../../DATASET.md)*
