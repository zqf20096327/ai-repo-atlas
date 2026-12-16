# conorbronsdon/avoid-ai-writing

⭐ 6,733 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/conorbronsdon/avoid-ai-writing) · [官网](https://chainofthought.show/go/avoid-ai-writing/) · 个人维护

**给 AI agent 用的英文去 AI 腔改写技能**

以目录式技能（SKILL.md + 规则目录）发布的写作工具，供 Claude Code、Codex、OpenClaw、Hermes 等 agentskills.io 兼容 agent 加载。提供 Rewrite/Detect/Edit/Structure 四种模式：检测 78 类 AI 写作模式（含 116 条词替换表、分 severity 分级），改写默认最多两轮并返回单一定稿与验证报告；支持 --iterate、--receipt 与可选 voice profile。规则与内置检测器按英文校准，明确声明其判定是信号而非作者归属证据。安装方式为 git clone 到各 agent 的技能目录或插件安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种模式：Rewrite（默认，最多两轮改写并验证）、Detect、Edit（就地编辑）、Structure（只审计结构不改写）
- 78 个模式类别与 116 条三档词替换表，目录在 CI 中强制校验
- 跨平台安装路径：Claude Code、Cowork、Codex、OpenClaw、Antigravity、Cursor 及单文件方式
- 可选 voice profile（casual/professional/technical/warm/blunt）与 --receipt 编辑记录

## 适用场景

- 发布前扫描并清除博客或文档里的 AI 写作痕迹
- 只检测不改写，审计不愿被改动的存量内容
- 对文章结构（论点重复、跑题次数）做专项审计
- 在多个 agent 环境间复用同一份改写规则集

## 场景标签

`AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Audit & rewrite content to remove AI writing patterns. A practical skill for any AI agent. Supports detect-only and 
> L14: A portable writing skill for Claude Code, Codex, OpenClaw, Hermes, and any other agentskills.io-compatible agent. A
> L21: - **Rewrite** (default) — flags AI patterns, applies up to two editing passes, verifies the result when possible, a

## 星数曲线

```mermaid
xychart-beta
    title "conorbronsdon/avoid-ai-writing 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 5574 --> 6838
    line [5679, 5707, 5732, 5754, 5768, 5849, 5978, 6107, 6311, 6347, 6380, 6404, 6423, 6447, 6491, 6509, 6531, 6541, 6566, 6587, 6627, 6658, 6677, 6696, 6705, 6733]
```

2026-11-17 5,679 → 2026-12-16 6,733（+1,054）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `69d4a2260268` · [字段定义](../../DATASET.md)*
