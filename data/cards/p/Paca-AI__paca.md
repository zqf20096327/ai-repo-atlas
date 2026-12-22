# Paca-AI/paca

⭐ 2,216 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Paca-AI/paca) · [官网](https://paca-ai.org)

**人机同板的 AI 原生开源项目管理平台，自托管可插件扩展**

Paca 是一个自托管的开源项目管理平台（Apache 2.0，Go 编写），核心机制是让 AI agent 与人类在同一 Scrum/Kanban 看板上以同等方式协作：agent 可被分配进 sprint、领取任务、参与编写 BDD/Gherkin 规格与系统设计文档，并通过 MCP 读写文档与任务。工作流、状态、字段、看板布局与 agent 行为均由项目级配置文件驱动，后端插件编译为 WASM 在沙箱中按能力权限运行，前端插件为标准模块包，UI 内置插件市场一键安装。适用于想以 Scrum 流程纳入 AI agent 作为团队成员的团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI agent 作为一等 Scrum 成员：进 sprint、领任务、实时更新状态
- MCP 服务器支持：Claude Code 等可将项目文档作为本地 Markdown 编辑后回推
- 配置驱动的流程与 WASM 沙箱插件系统（含插件市场）
- Git 集成：agent 可在 pull request 上回复、提交、审查并修复 CI

## 适用场景

- 团队希望 AI agent 以成员身份参与 sprint 规划与任务执行
- 通过 MCP 让编辑器/agent 直接读写项目文档
- 自托管替代商业项目管理工具并按插件定制流程

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L45: Paca is a **non-profit, community-driven** project: a **self-hosted project management platform** where AI agents a
> L141: - **Edit documents as files over MCP** — let Claude Code or any editor work on your project docs as local Markdown
> L96: **Plugin system:** extend or replace any part of Paca via plugins. Plugins are compiled to **WebAssembly (WASM)** f

## 星数曲线

```mermaid
xychart-beta
    title "Paca-AI/paca 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2080 --> 2228
    line [2092, 2097, 2102, 2109, 2112, 2116, 2119, 2122, 2123, 2135, 2145, 2150, 2160, 2170, 2179, 2183, 2185, 2189, 2195, 2202, 2205, 2208, 2214, 2216, 2216]
```

2026-11-23 2,092 → 2026-12-22 2,216（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `883548f0b7eb` · [字段定义](../../DATASET.md)*
