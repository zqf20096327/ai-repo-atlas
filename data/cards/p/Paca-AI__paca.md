# Paca-AI/paca

⭐ 2,230 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Paca-AI/paca) · [官网](https://paca-ai.org) · 组织维护

**自托管项目管理平台：人类与 AI agent 同板协作的 Scrum 工具**

自托管的项目管理平台，核心是让 AI agent 以团队成员身份加入 Scrum 流程：agent 被分配进 sprint、在 Scrumban 板上领取任务并实时更新状态、与产品负责人协作编写 BDD/Gherkin 场景、在 Git 上响应 PR 评论并推送提交。工作流、数据模型与 UI 均可通过配置文件和 WASM 插件定制，插件运行在沙箱中并按能力声明权限；内置插件市场、IAM 式角色授权、SSO/MFA、文档协作编辑，支持经 MCP 以文件方式读写项目文档。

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

- AI agent 作为一等 Scrum 成员：领任务、写 BDD 规格、参与回顾
- 插件系统编译为 WASM，沙箱运行并按能力声明权限
- IAM 式角色授权，策略可细化到单个任务或文件夹
- MCP 服务器支持将项目文档作为本地 Markdown 文件编辑

## 适用场景

- 让 AI agent 参与冲刺规划并直接在任务板上干活
- 在 PR/issue 中 @ agent 完成代码提交、评审和修 CI
- 通过配置与插件定制团队的专属工作流与看板
- 自托管替代托管型项目管理工具、数据留在自己服务器

## 场景标签

 · 领域:项目管理/协作工具

## 证据(README 行号)

> L45: Paca is a **non-profit, community-driven** project: a **self-hosted project management platform** where AI agents a
> L49: Everything about Paca — its workflow, its data model, its UI — is **configurable and extendable via plugins**.
> L96: **Plugin system:** extend or replace any part of Paca via plugins. Plugins are compiled to **WebAssembly (WASM)** f

## 星数曲线

```mermaid
xychart-beta
    title "Paca-AI/paca 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2090 --> 2242
    line [2102, 2109, 2112, 2116, 2119, 2122, 2123, 2135, 2145, 2150, 2160, 2170, 2179, 2183, 2185, 2189, 2195, 2202, 2205, 2208, 2214, 2216, 2221, 2225, 2230]
```

2026-11-26 2,102 → 2026-12-25 2,230（+128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `3ea7dece6c4f` · [字段定义](../../DATASET.md)*
