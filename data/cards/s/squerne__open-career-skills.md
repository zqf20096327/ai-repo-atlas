# squerne/open-career-skills

⭐ 36 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/squerne/open-career-skills) · [官网](https://jobmentis.com/?ref=oss-prompts) · 组织维护

**求职者的 Claude Code 技能集：基于真实履历改简历、模拟面试**

将 JobMentis 的提示词架构开源为 8 个可安装的 Claude 技能：CV 优化、STAR 故事库、LinkedIn 内容规划、求职信、模拟面试、职位搜索、git 成就挖掘、ATS 侦测，并可组合为 /apply 端到端流程。核心机制是拒绝编造用户事实：缺数据时向用户提问而非估计，评审 subagent 逐条核对草稿中的声明。个人数据以本地 markdown 文件存储并被 git-ignore。支持 Claude Code/Desktop 插件、Cowork zip 上传，SKILL.md 格式亦可在 Codex/Cursor/Gemini CLI 中运行（仅 Claude Code 经端到端测试）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个求职技能与 /apply 流水线，含独立的声明评审 subagent
- 反编造规则：缺数字时提问用户，缺口如实报告
- 个人档案/故事库本地文件存储并默认 git-ignore
- SKILL.md 格式兼容 Codex、Cursor、Gemini CLI、Antigravity

## 适用场景

- 针对具体职位描述重写简历并保留真实数据
- 从 git 历史提取可引用的工作成就
- 模拟面试排练并按结构/具体性/量化维度复盘
- 探测公司使用的 ATS 系统并给出简历规则

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: **The prompt architecture behind JobMentis, open-sourced as installable Claude skills.**
> L10: Generic AI career advice gets people rejected: polished emptiness, invented metrics, "results-driven professional" 
> L12: Run them locally in Claude Code or Claude Desktop, on your own subscription, with your data on your machine.

## 星数曲线

```mermaid
xychart-beta
    title "squerne/open-career-skills 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 29 --> 37
    line [30, 33, 34, 35, 36, 36]
```

2026-11-24 30 → 2026-12-23 36（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0df55ab0ee18` · [字段定义](../../DATASET.md)*
