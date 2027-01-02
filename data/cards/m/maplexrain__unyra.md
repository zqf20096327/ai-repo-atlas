# maplexrain/unyra

⭐ 201 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/maplexrain/unyra) · 个人维护 · 中文 README

**本地优先的 AI 探索式学习桌面应用**

Unyra 是面向学习者的桌面应用：把一个问题转成学习目标，由大纲分解为知识节点图，多角色 agent 团队（导师、出题、设计三个长期角色）生成教学文档、练习与课堂，并附引用来源。数据与文档存储在本地，模型请求仅发往用户配置的 provider。支持 Markdown/KaTeX/Mermaid 渲染、PDF/网页精读、全屏考试与本地判分、插件与 MCP/skills 扩展。提供 Windows 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多角色 agent 协作生成课程、练习与可玩课堂，交付物附引用来源
- 目标→大纲→知识节点图的本地文档体系，支持 .unr 打包导入导出
- 内置多 provider 接入，每个 agent 可独立配置模型、工作流、MCP 与 skills
- 全屏考试流程：本地判分、错题讲解、手写答题卡上传

## 适用场景

- 把想弄懂的问题拆成知识图谱并逐节点学习
- 让 AI 导师基于真实参考资料写讲义并出题判卷
- 在本地整理管理学习文档、笔记、视频与 PDF 材料

## 场景标签

`知识库管理` `知识图谱` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  **A local-first AI desktop app for exploratory learning**
> L29: - **AI writes directly**. Agents use the single `execute` tool to call document, node, exam, web, and other APIs in
> L123: - **Models**: DeepSeek is the default; built-in providers include DeepSeek, Kimi, Zhipu GLM, Alibaba Cloud Bailian

## 星数曲线

```mermaid
xychart-beta
    title "maplexrain/unyra 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 152 --> 205
    line [156, 157, 158, 162, 163, 164, 167, 174, 177, 181, 184, 192, 198, 201, 201]
```

2026-12-04 156 → 2027-01-02 201（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `262f9412e9e8` · [字段定义](../../DATASET.md)*
