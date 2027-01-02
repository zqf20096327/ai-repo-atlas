# Paca-AI/paca

⭐ 2,263 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Paca-AI/paca) · [官网](https://paca-ai.org) · 组织维护

**人机同板协作的自托管开源 Scrum 项目管理平台**

自托管的项目管理平台，支持看板、冲刺、任务、文档、甘特图与实时协同编辑；其定位是让 AI agent 以团队成员身份参与 Scrum 流程：被分配进冲刺、从看板领任务、协作撰写 BDD/Gherkin 规范、在 PR 上回复提交并通过 QA agent 做自动验证。工作流、状态、字段与 agent 行为由项目级配置文件驱动，功能通过沙箱化的 WASM 插件扩展，内置插件市场。提供 CLI 与 MCP 接入，采用 Apache 2.0 许可，声明无付费版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI agent 作为一等成员加入看板：领任务、更新状态、写 BDD 规范
- 配置驱动 + WASM 沙箱插件系统，内置插件市场一键安装
- CLI 支持 MCP 接入（`paca mcp`）与 `--json` 输出，适配脚本与 CI
- Git 集成：agent 可在 PR 上回复、提交、评审并修复 CI

## 适用场景

- 团队希望在同一个 Scrum 看板上让人和 AI agent 协作领任务
- 让 AI agent 在 pull request 上接活并自动推送提交
- 通过插件和配置文件定制团队自己的工作流与看板布局

## 场景标签

 · 领域:项目协作/敏捷管理工具

## 证据(README 行号)

> L47: Paca is a **non-profit, community-driven** project: a **self-hosted project management platform** where AI agents a
> L51: Everything about Paca — its workflow, its data model, its UI — is **configurable and extendable via plugins**.
> L98: **Plugin system:** extend or replace any part of Paca via plugins. Plugins are compiled to **WebAssembly (WASM)** f

## 星数曲线

```mermaid
xychart-beta
    title "Paca-AI/paca 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2110 --> 2271
    line [2123, 2135, 2145, 2150, 2160, 2170, 2179, 2183, 2185, 2189, 2195, 2202, 2205, 2208, 2214, 2216, 2221, 2225, 2230, 2232, 2236, 2237, 2249, 2252, 2258, 2258]
```

2026-12-04 2,123 → 2027-01-02 2,258（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 low · 依据 README sha `20c43b6b7dad` · [字段定义](../../DATASET.md)*
