# mherschberg/Throughstone

⭐ 18 · Shell · BSD-3-Clause · 推送 2026-12-18 · [GitHub](https://github.com/mherschberg/Throughstone) · [官网](https://throughstone.org) · 个人维护

**架构优先的脚手架：带 AI 编码代理从想法到蓝图到实现**

一套以 Markdown 模板与 shell 脚本组成的项目脚手架，配合 Claude Code、Codex 等 AI 编码代理使用：先产出架构文档与 ADR 决策记录（不写应用代码），再把工作拆成代理可在新上下文中执行的小步 STEPs；提供 kickoff 访谈、经验水平/沟通风格本地配置、协作约定（branch-per-STEP、STEP 编号预留）与 doctor 检查脚本。定位为面向长期维护的软件项目，作者自述不适合一次性原型；支持 solo 与团队两种布局，方法论文档为纯 Markdown，脚本依赖 bash/git/perl。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 架构先行：首阶段仅产出架构文档与 ADR，不写应用代码
- 工作拆为 Phases→STEPs→substeps，每步适配代理新上下文执行
- 多开发者与多代理协作约定（branch-per-STEP、重叠警告）
- 可调的经验水平与解释详略配置，访谈式采集需求

## 适用场景

- 用 AI 代理从想法启动一个新软件项目并沉淀架构决策
- 给初级开发者或非技术创始人一个可复审的开发流程
- 为需要长期维护的内部工具建立文档与决策记录体系

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A starting structure for building a software project *architecture-first*, with an AI
> L6: coding agent (Claude Code, Codex, etc.) as your collaborator. You bring an idea — roughly a

## 星数曲线

```mermaid
xychart-beta
    title "mherschberg/Throughstone 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-04", "2026-12-17", "2026-12-21"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-11-22 15 → 2026-12-21 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8df44a5ea0cb` · [字段定义](../../DATASET.md)*
