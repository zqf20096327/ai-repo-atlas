# HikaruEgashira/parsentry

⭐ 49 · Rust · AGPL-3.0 · 推送 2026-11-23 · [GitHub](https://github.com/HikaruEgashira/parsentry) · [官网](https://hikaruegashira.github.io/parsentry/) · 个人维护

**AI Agent 的代码仓库安全扫描编排器**

Parsentry 分析仓库结构、枚举攻击面并按攻击面生成分析提示词，由 Agent 运行时（Claude Code、Codex CLI、OpenCode、Crush）驱动并行扫描循环。工作流分威胁建模、逐攻击面分析（输出 SARIF）、报告三个阶段，支持全量/增量/模型 diff 三种扫描模式，`scan` 是唯一必需命令。附带 webhook 服务器提供 runs/findings 查询与 GitHub push/PR 事件触发的增量扫描，可输出 PDF 报告。适合为使用 Claude Code 等 CLI Agent 的开发者提供仓库安全分析流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仓库→威胁模型→并行攻击面分析→SARIF/报告的扫描流水线
- 按状态自动选择全量、增量或模型 diff 扫描模式
- Webhook 服务器支持 GitHub push/PR 事件触发增量扫描
- npx skills add 安装为 Agent Skill，由 Agent 自动派发扫描

## 适用场景

- 让 Claude Code 等 CLI Agent 自动扫描目标仓库的安全问题
- GitHub push/PR 事件自动触发增量安全扫描
- 对扫描结果按 verdict/level/CWE 过滤查询（API）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Security Scan orchestrator for AI Agents.**
> L5: Parsentry analyzes repository structure, enumerates attack surfaces, and generates per-surface analysis prompts. An 

## 星数曲线

```mermaid
xychart-beta
    title "HikaruEgashira/parsentry 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-11-21", "2026-12-01"]
    y-axis "stars" 46 --> 50
    line [47, 48, 49, 49]
```

2026-10-29 47 → 2026-12-01 49（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `3e70fa0ef350` · [字段定义](../../DATASET.md)*
