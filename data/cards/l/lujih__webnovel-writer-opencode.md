# lujih/webnovel-writer-opencode

⭐ 232 · Python · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/lujih/webnovel-writer-opencode) · [官网](https://wnw.cszxorx.dpdns.org) · 个人维护 · 中文 README

**让网文作者在 OpenCode 中进行 200 万字级长篇连载创作**

基于 OpenCode 框架的 AI 长篇网文创作系统，改编自 lingfengQAQ/webnovel-writer。通过三层 RAG 上下文、故事合约引擎、SSOT 事件溯源与 Graph-RAG 实体图谱应对 AI 写作中的遗忘、幻觉和风格漂移问题。提供项目初始化、大纲规划、单章/批量写作、6 维度审查、章节修复、导出与发布（番茄/七猫）等斜杠命令，含只读诊断命令与仪表盘。要求 Node.js ≥22、Python 3.10+、OpenCode 2.x（V2-only，不支持 1.x）。GPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层 RAG 上下文 + 故事合约引擎 + SSOT 事件溯源维持长篇一致性
- Graph-RAG 实体关系图谱与 Code Checker 硬约束阻断
- 6 维度结构化审查管线与 CED 一致性错误密度指标
- 叙事预报生成 2-5 个候选未来分支（确定性模板，不依赖 LLM）

## 适用场景

- 连载 200 万字量级网文时保持前文设定与伏笔一致
- 通过 OpenCode 斜杠命令完成从大纲到发布的全流程写作
- 写作前生成候选剧情分支并选定追加进章纲
- 用只读诊断命令核对项目数据一致性

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L52: Webnovel Writer for OpenCode 是一个面向长篇中文网文的 AI 辅助写作系统。它通过分层 RAG 检索、故事合约引擎和结构化质量审查，解决 AI 在连载创作中的"遗忘"和"幻觉"问题，支持从项目初始化到平
> L66: npx @cszx/webnovel-writer-opencode init
> L303: |**OpenCode**|AI 编程助手框架，提供了 Skills 和 Agents 运行时|

## 星数曲线

```mermaid
xychart-beta
    title "lujih/webnovel-writer-opencode 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-19", "2026-11-25", "2026-11-28", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 221 --> 233
    line [222, 226, 227, 228, 229, 230, 231, 232, 232]
```

2026-11-07 222 → 2026-12-18 232（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d23a44d983a6` · [字段定义](../../DATASET.md)*
