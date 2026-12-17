# talirezun/the-curator

⭐ 108 · JavaScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/talirezun/the-curator) · 个人维护

**把阅读资料编译成自持 Markdown 知识库，并作为 agent 的共享上下文**

桌面应用（Windows/Mac 安装包、Linux 手动安装），将用户读入的 PDF/Markdown/文本由 AI 编译成带链接的 Markdown wiki（每来源约 18–20 个实体与概念页），而非纯检索；支持带引用的自然语言问答与 3D 关系地图。三种形态：个人 brain、团队共享 brain（基于用户自己的 GitHub 仓库）、agent brain（通过 MCP 连接 agent harness，跨会话/机器续接 handoff 并支持多 agent 编排）。费用方面应用免费，仅连接的 AI 提供商按调用计费，Gemini 有免费层可试用。局限：未强制 agent 保存 handoff，实测无指令时 Claude Code 4 次运行 0 次保存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 将每个来源编译为带链接的实体/概念页，新来源深化已有页面而非复制
- Ask 问答带页面引用，3D 地图显示回答读取与引用的页面
- 通过 MCP 一键连接任意 agent harness，跨会话/模型/机器续接工作状态
- 团队共享 brain 运行在团队自己的 GitHub 仓库，组织亦免费

## 适用场景

- 把读过的论文和文档积累成个人可搜索之外的结构化知识库
- 让 Coding agent 在不同会话和机器间从上次的 handoff 续接工作
- 研究小组或公司共建并共享同一份 wiki
- 用 Tasks 让多个 agent 分工规划与构建

## 场景标签

`Agent 记忆` `知识库管理` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L19: A second brain that compiles what you read into a wiki that compounds, shares it with your team, and gives every AI
> L31: switch tool, model or computer. The Curator's answer is structural: **compiled knowledge, not retrieval**, kept as
> L66: - **Connect any agent harness in one press** from Setup: a preview, a kept copy of every file and Undo for 30 days;

## 星数曲线

```mermaid
xychart-beta
    title "talirezun/the-curator 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-29", "2026-12-17"]
    y-axis "stars" 102 --> 109
    line [103, 104, 105, 107, 108, 108]
```

2026-11-18 103 → 2026-12-17 108（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8dec7e928ae6` · [字段定义](../../DATASET.md)*
