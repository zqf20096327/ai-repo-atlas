# AyinkxLab/ai-code-assistant

⭐ 33 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/AyinkxLab/ai-code-assistant) · [官网](https://ai-code-assistant-ayinkx.vercel.app) · 组织维护

**面向开发者的项目上下文 AI 代码审查与协作工作台**

基于 Flask 的 AI 开发者工作台，用户可连接 GitHub 仓库，围绕项目上下文进行 AI 对话、代码审查与质量分析，并查看结构化的审查结果与历史。支持仓库/issue/PR 分析、项目导入与文件检索、带权限的团队工作区协作，以及基于能力的插件系统（默认 fail-closed 的网络与安装策略）。所有 LLM 调用写入仅含元数据的用量台账，支持预算限制与成本估算。源码方式运行，通过 git clone 启动后访问 localhost:5000。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于项目上下文的 AI 对话与代码审查（非纯聊天工具）
- GitHub 仓库/issue/PR 分析与团队工作区协作
- fail-closed 的插件系统：默认禁用远程目录与插件出站请求
- append-only 用量台账与月度 token/成本预算强制限制

## 适用场景

- 让 AI 基于真实代码库回答问题并做代码审查
- 团队在带权限的工作区里协作评审 PR 与项目质量
- 在隔离默认策略下试验插件化 AI 工作流

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: - Chat with AI over project and repository context
> L16: - Run AI code review and quality analysis
> L45: - Developers who want AI help grounded in their actual codebase

## 星数曲线

```mermaid
xychart-beta
    title "AyinkxLab/ai-code-assistant 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-02", "2026-12-12"]
    y-axis "stars" 22 --> 34
    line [23, 33, 33]
```

2026-11-13 23 → 2026-12-12 33（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3fed8f054de2` · [字段定义](../../DATASET.md)*
