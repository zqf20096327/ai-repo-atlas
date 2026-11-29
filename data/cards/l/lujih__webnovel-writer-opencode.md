# lujih/webnovel-writer-opencode

⭐ 229 · Python · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/lujih/webnovel-writer-opencode) · [官网](https://wnw.cszxorx.dpdns.org) · 个人维护 · 中文 README

**网文作者的 OpenCode 长篇连载 AI 写作系统**

基于 OpenCode 框架的长篇中文网文写作系统，改编自 lingfengQAQ/webnovel-writer，通过三层 RAG 上下文、故事合约引擎、SSOT 事件溯源、Graph-RAG 实体图谱和 6 维度审查管线应对连载中的遗忘、幻觉与风格漂移，v3.0 新增一致性错误密度、叙事预报与门禁分层机制。功能覆盖从项目初始化、大纲规划到批量写作、审查润色及番茄小说发布，经 npx 安装至 OpenCode 工作区后以斜杠命令调用。要求 Node.js ≥22、Python 3.10+ 与 OpenCode 2.x。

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

- 三层 RAG 上下文 + 故事合约引擎 + SSOT 事件溯源维持设定一致性
- Graph-RAG 实体关系图谱与 Code Checker 硬约束阻断幻觉
- 6 维度结构化审查、CED 指标与写章前候选分支的叙事预报
- 斜杠命令覆盖初始化/写作/审查/导出/发布（番茄、七猫适配器）

## 适用场景

- 在 OpenCode 中连载 200 万字量级的长篇网文并保持前后设定一致
- 批量赶稿并用审查管线把控章节质量
- 初始化新书项目并规划大纲、追踪伏笔
- 一键将成稿发布到番茄小说平台

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L52: Webnovel Writer for OpenCode 是一个面向长篇中文网文的 AI 辅助写作系统。它通过分层 RAG 检索、故事合约引擎和结构化质量审查，解决 AI 在连载创作中的"遗忘"和"幻觉"问题，支持从项目初始化到平
> L66: npx @cszx/webnovel-writer-opencode init
> L106: 所有功能通过 OpenCode 的斜杠命令调用：

## 星数曲线

```mermaid
xychart-beta
    title "lujih/webnovel-writer-opencode 星数(近 11 点)"
    x-axis ["2026-10-24", "2026-10-25", "2026-10-26", "2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-25", "2026-11-28", "2026-11-29"]
    y-axis "stars" 220 --> 230
    line [221, 222, 223, 225, 226, 222, 226, 227, 228, 229, 229]
```

2026-10-24 221 → 2026-11-29 229（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2a757b8ecc2b` · [字段定义](../../DATASET.md)*
