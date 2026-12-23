# existential-birds/daydream

⭐ 23 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/existential-birds/daydream) · [官网](https://daydream.tools) · 个人维护

**对 Git 变更做 agentic AI 代码审查的开源 CLI**

daydream 是一个面向开发者的命令行工具，对 Git 仓库的变更运行 agentic AI 代码审查，可选执行修复、运行测试并提交推送；每次 agent 交互记录本地 OpenTelemetry 轨迹供研究使用，可经 daydream-atif 导出为 ATIF 轨迹供评测框架使用。支持 Claude（默认）、Codex、Pi 三种后端，可发内联 PR 评论（需 gh CLI），提供自托管 GitHub bot 与无头自动化审查；审查质量在公开基准 AACR-Bench 与 ReviewBench 上度量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- report-only 审查、--fix 修复并测试提交、--comment 内联 PR 评论三种模式
- 支持 Claude / Codex / Pi 多后端，默认 Claude 经 claude-agent-sdk 接入
- 本地记录 OpenTelemetry 交互证据，可导出 ATIF 轨迹用于评测研究
- 提供自托管 GitHub bot 与带退出码文档的无头自动化审查

## 适用场景

- 在提交或开 PR 前对本地 Git 变更跑一次 AI 代码审查
- 让审查 agent 自动给出修复并通过测试后提交推送
- 收集代码审查轨迹数据用于训练/评测开放权重模型

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L19: Daydream is an open-source CLI for agentic AI code review of Git changes. It
> L20: can also fix findings, run tests, and record local

## 星数曲线

```mermaid
xychart-beta
    title "existential-birds/daydream 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-22", "2026-12-23"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-24 22 → 2026-12-23 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `119de3b2a5f2` · [字段定义](../../DATASET.md)*
