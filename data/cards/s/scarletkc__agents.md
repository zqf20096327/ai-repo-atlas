# scarletkc/agents

⭐ 233 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/scarletkc/agents) · 个人维护

**面向 AI 编码代理的可复用 SKILL.md 技能集**

以 SKILL.md 格式组织的技能集合，供 Claude Code、Codex CLI 及其他读取该格式的编码代理使用，收录 13 个技能，涵盖把任务委派给外部 CLI（antigravity/codex/devin/grok）、写作与文案、变更范围控制、worktree-PR 流程、图片水印等；技能摘要由自身元数据生成，可通过 gh skill 或 npx skills CLI 按单个技能安装，并提供 Python 脚本打包为 ZIP 供网页应用上传，CLI 类技能捆绑共享任务运行时以支持独立安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个 SKILL.md 格式技能，可被多种编码代理读取
- 提供 GitHub CLI 与 skills CLI 两种按技能安装方式
- Python 脚本将技能打包为 ZIP 供网页应用上传
- CLI 类技能捆绑共享任务运行时，可独立安装

## 适用场景

- 为我的编码代理挑选安装写作、规划或流程类技能
- 让代理把难任务委派给 Codex/Devin/Grok 等外部 CLI
- 以统一技能约束变更范围与产品文档写作

## 场景标签

`编码 Agent` `AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Skills for AI coding agents: Claude Code, Codex CLI, and anything else that
> L17: |Skill|Summary|
> L39: ## Install skills

## 星数曲线

```mermaid
xychart-beta
    title "scarletkc/agents 星数(近 6 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-14"]
    y-axis "stars" 226 --> 233
    line [227, 228, 229, 230, 232, 232]
```

2026-11-15 227 → 2026-12-14 232（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `69e93693601a` · [字段定义](../../DATASET.md)*
