# fengshao1227/ccg-workflow

⭐ 6,007 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/fengshao1227/ccg-workflow) · [官网](https://ccg.fengshao1227.com) · 个人维护 · 中文 README

**Claude Code 多模型协作工作流引擎：自动编排 Codex/Gemini 等执行**

以 npm 包分发的 Claude Code 工作流引擎：用户输入 /ccg:go 一条命令后，Claude Code 作为主编排器分析意图、从 10 个内置策略中自动选择（如 full-collaborate、debug-investigate、review-audit），通过 Go 编译的 codeagent-wrapper 把任务分派给 Codex、Grok、Kimi Code 等外部模型做并行分析与评审。机制上依赖 4 个 Hook 脚本在每轮回注状态以防上下文压缩丢失，配合持久化任务目录、质量门禁与领域知识文件自动注入。支持独立技能安装、OpenCode worker、DeepSeek Harness 内嵌运行；运行需 Node.js 与 Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个内置策略按任务类型与复杂度自动选择
- Hook Engine 每轮回注入状态，上下文在压缩后保留
- 通过 Go 二进制桥接 Codex/Grok/Kimi Code 等外部模型
- 质量门禁：安全/质量/变更/模块校验与文档自动生成

## 适用场景

- 在 Claude Code 中让多模型并行分析与交叉评审复杂功能开发
- 复杂 bug 的多模型联合诊断
- 代码重构与代码审查的自动化流程编排
- 技术调研任务的多路探索

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L104: **CCG is a workflow engine for Claude Code.** It turns Claude into a multi-model orchestrator — Claude stays in co
> L116: **Claude Code** is the lead orchestrator. It analyzes your intent, selects a strategy, and manages the entire work

## 星数曲线

```mermaid
xychart-beta
    title "fengshao1227/ccg-workflow 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 5985 --> 6009
    line [5987, 5992, 5994, 5990, 5991, 5993, 5995, 5997, 5999, 5998, 6001, 6002, 6003, 6007, 6006, 6005, 6004, 6005, 6006, 6004, 6005, 6006, 6007, 6006, 6007]
```

2026-11-26 5,987 → 2026-12-25 6,007（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a90dbcffafed` · [字段定义](../../DATASET.md)*
