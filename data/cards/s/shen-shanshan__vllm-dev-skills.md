# shen-shanshan/vllm-dev-skills

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/shen-shanshan/vllm-dev-skills) · [官网](https://shen-shanshan.github.io/vllm-dev-skills/) · 个人维护 · 中文 README

**为 vLLM 开发者提供的 Claude Code 技能集，覆盖开发全流程**

面向 vLLM 开发者与社区贡献者的 Claude Code agent 技能合集，包含 22 个技能，按环境准备、需求发现、代码阅读、功能设计、代码贡献、性能优化、代码评审、技术写作等阶段组织。技能可组合成一个开发闭环：用自然语言描述任务，agent 按描述自动选择技能，技能间可互相调用。多个技能专注 AMD ROCm/AMD GPU 路径的代码贡献与 PR 评审，写作类技能输出中文教程、博客及知乎、公众号文案。作者建议 fork 后按个人环境与风格定制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个技能覆盖 vLLM 开发生命周期：发现、学习、设计、开发、优化、评审、写作
- 技能可互相调用，自然语言描述任务即可由 agent 自动匹配技能
- 专注 AMD ROCm 路径的代码开发与 PR 评审技能（含 FlyDSL kernel 编写）
- 提供中文教程生成与知乎、微信公众号、英文官方博客风格的写作技能

## 适用场景

- 在 ROCm nightly 容器中一键准备 vLLM 开发环境
- 为 vLLM 功能和模型生成中文技术教程
- 批量评审 AMD/ROCm 相关 PR 并生成英文评审评论
- 对比 profiler trace 寻找 kernel 优化机会

## 场景标签

`编码 Agent` `代码审查` `AI 写作` `教程课程` · 领域:编码与开发

## 证据(README 行号)

> L7: A curated collection of Claude Code agent skills that accelerate the entire vLLM development lifecycle — from unders
> L44: These skills are not meant to be called one by one. Together they cover one development loop, from finding a proble
> L54: ### 👩‍💻 As a Developer

## 星数曲线

```mermaid
xychart-beta
    title "shen-shanshan/vllm-dev-skills 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-23"]
    y-axis "stars" 32 --> 41
    line [33, 35, 36, 37, 38, 39, 40, 40]
```

2026-11-24 33 → 2026-12-23 40（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `b29e690051f8` · [字段定义](../../DATASET.md)*
