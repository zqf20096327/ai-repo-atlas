# LYmmt369/human-first-agent-writing

⭐ 64 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/LYmmt369/human-first-agent-writing) · 个人维护 · 中文 README

**给 Claude Code 用户的多 Agent 写作工作流技能**

以 SKILL.md 形式提供的多角色写作工作流：定义 Chief、Researcher、Writer、Editor、Fact-Checker、Archivist 六个角色的提示词与协作流程，支持主编统筹、指定单个角色、任务分类三种调用方式，配合 Human Voice 协议与三层质量检查。安装方式为将仓库复制到 ~/.claude/skills 目录。README 明确说明其本身不提供搜索、浏览器或并发能力，取决于所宿主的 Agent 平台；另附 AI 生成内容标识合规提醒。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个专业角色 Agent 与结构化多阶段工作流程
- 三种调用方式：主编协调 / 指定角色 / [task:分类] 快速模式
- Human Voice 协议与 3 层质量检查机制
- 可与其他 SKILL 组成内容生产、研究分析、技术文档管道

## 适用场景

- 用 Claude Code 完成从调研到成稿的文章创作
- 对技术细节做事实核查与数据验证
- 将多个 SKILL 组合为研究分析与文档生产管道

## 场景标签

`多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L8: **🎯 A practical multi-agent writing workflow for research, drafting, editing, and fact-checking.**
> L95: 复杂任务使用 `Chief`，单一步骤直接调用对应角色。这个项目是工作流提示，不会凭空提供搜索、浏览器或并发能力；可用能力取决于你的 Agent 宿主。
> L310: - ✅ **Claude Code 原生**：完美集成 SKILL 系统

## 星数曲线

```mermaid
xychart-beta
    title "LYmmt369/human-first-agent-writing 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-26"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-11-27 63 → 2026-12-26 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `385cdd36542e` · [字段定义](../../DATASET.md)*
