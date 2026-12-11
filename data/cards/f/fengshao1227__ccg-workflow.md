# fengshao1227/ccg-workflow

⭐ 6,002 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/fengshao1227/ccg-workflow) · [官网](https://ccg.fengshao1227.com) · 个人维护 · 中文 README

**面向 Claude Code 用户的多模型编排工作流引擎**

以 npm 包分发的 Claude Code 工作流引擎：Claude 作为主编排者，通过 Go 编写的 codeagent-wrapper 桥接将专项任务派发给 Codex、Grok、Kimi Code、Antigravity 等外部模型协作执行。内置 10 种按任务复杂度自动选择的策略、4 个向每轮会话注入状态的 Hook、持久化任务目录、质量门禁命令与 10 个领域 51 个知识文件；v3.7 起支持独立安装 skills，另含 DeepSeek Harness 内嵌模式 dsh-ccg。需已安装 Claude Code，doctor 仅做本地配置检查。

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

- 10 种自动选择的执行策略，含 dual/dual-parallel 多模型协作模式
- 4 个 Hook 脚本每轮注入状态，上下文在 compaction 后保留
- 可独立安装的 skills 体系（verify-quality、seo-page-builder 等）
- dsh-ccg 以包内形式原生运行于 DeepSeek Harness

## 适用场景

- 在 Claude Code 中让多模型并行分析与交叉审查代码
- 中大型功能开发走规划-实现-审查的门禁流程
- 为 Claude Code 配置第三方 API 网关作为上游

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L98: **CCG is a workflow engine for Claude Code.** It turns Claude into a multi-model orchestrator — Claude stays in con
> L110: **Claude Code** is the lead orchestrator. It analyzes your intent, selects a strategy, and manages the entire work

## 星数曲线

```mermaid
xychart-beta
    title "fengshao1227/ccg-workflow 星数(近 20 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 5980 --> 6004
    line [5986, 5985, 5984, 5982, 5983, 5984, 5985, 5987, 5992, 5994, 5990, 5991, 5993, 5995, 5997, 5999, 5998, 6001, 6002, 6002]
```

2026-11-12 5,986 → 2026-12-11 6,002（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `749fdabb02aa` · [字段定义](../../DATASET.md)*
