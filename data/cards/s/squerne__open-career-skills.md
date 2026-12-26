# squerne/open-career-skills

⭐ 38 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/squerne/open-career-skills) · [官网](https://jobmentis.com/?ref=oss-prompts) · 组织维护

**面向求职者的 8 个 Claude Code 技能：不编造事实的简历与面试工具集**

JobMentis 开源的 8 个可安装 Claude 技能，覆盖简历优化、STAR 故事库、LinkedIn 内容规划、求职信、模拟面试、职位搜索、git 成就挖掘与 ATS 识别，并组成 /apply 端到端流水线（含独立 reviewer 子代理审计每条声明是否有出处）。核心机制是缺数据时向用户提问而非编造，个人数据通过 git-ignored 文件留在本地。支持 Claude Code 工作区/插件、Cowork zip 上传、其他编码代理（AGENTS.md）及纯聊天粘贴五种安装方式；求职搜索与 /apply 需要文件与网页工具。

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

- 8 个技能组成 /apply 端到端流水线，独立 reviewer 子代理审计无出处声明
- 反编造机制：缺失指标时向用户提问而非估算
- 个人数据（profile/story-bank/output）git-ignored 设计，留在本地
- 支持 Claude Code、Cowork、Codex、Cursor、Gemini CLI 等多种运行环境

## 适用场景

- 针对具体职位描述重写简历并诚实报告能力差距
- 从 git 提交历史提取真实工作成就构建面试故事库
- 识别目标公司使用的 ATS 系统并调整简历规则
- 模拟面试排练并按结构/具体性/量化维度复盘

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L1: Open Career Skills: Claude skills for the job hunt that refuse to invent facts about you
> L5: **The prompt architecture behind JobMentis, open-sourced as installable Claude skills.**
> L12: Run them locally in Claude Code or Claude Desktop, on your own subscription, with your data on your machine.

## 星数曲线

```mermaid
xychart-beta
    title "squerne/open-career-skills 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 29 --> 39
    line [30, 33, 34, 35, 36, 37, 38, 38]
```

2026-11-27 30 → 2026-12-26 38（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `24fae9bfac79` · [字段定义](../../DATASET.md)*
