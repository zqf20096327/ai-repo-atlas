# Paca-AI/paca

⭐ 2,160 · Go · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Paca-AI/paca) · [官网](https://paca-ai.org) · 组织维护

**AI 原生自托管项目管理平台：人与 AI agent 同板协作**

自托管、Apache 2.0 开源的敏捷项目管理平台，定位为 Jira/Trello/ClickUp/Monday 的开源替代。核心机制：AI agent 作为 Scrum 团队成员加入看板，参与 sprint 规划、认领任务、协作编写 BDD/Gherkin 规范；工作流/数据模型/UI 全部可通过配置文件与 WASM 插件（沙箱+能力权限模型）定制扩展，内置插件市场。附带 MCP Server、Git 集成（GitHub 优先）、IAM 式角色权限与 Jev AI 决策引擎（BYOK）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI agent 作为一等 Scrum 队友：认领任务、实时更新状态、协作写 BDD 规范
- WASM 插件系统：沙箱运行、能力声明式权限，UI 内一键安装社区插件
- Git 集成：在 PR/issue 中 @ agent，回复、提交、评审、修 CI（GitHub 优先，SPI 可扩展）
- IAM 式角色授权与 Jev AI 任务自动填充/自动分配（BYOK，opt-in）

## 适用场景

- Scrum 团队想让 AI agent 与人同板协作而不是外挂聊天机器人
- 需要自托管、可深度插件化定制的项目管理工具
- 在 PR/issue 中指派 agent 处理代码评审与 CI 修复

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L45: Paca is a **non-profit, community-driven** project: a **self-hosted project management platform** where AI agents a
> L55: |**AI integration**|Chatbot add-ons, peripheral automation|AI agents as first-class Scrum teammates|
> L61: |**Source**|Closed / proprietary|**100% open-source (Apache 2.0)**|

## 星数曲线

```mermaid
xychart-beta
    title "Paca-AI/paca 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2036 --> 2160
    line [2046, 2053, 2054, 2059, 2063, 2065, 2071, 2076, 2079, 2082, 2085, 2089, 2092, 2097, 2102, 2109, 2112, 2116, 2119, 2122, 2123, 2135, 2145, 2150, 2150]
```

2026-11-08 2,046 → 2026-12-08 2,150（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `6c2d7510f29c` · [字段定义](../../DATASET.md)*
