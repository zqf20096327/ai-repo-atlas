# chainreactors/cyber-harness

⭐ 534 · Go · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/chainreactors/cyber-harness) · 组织维护 · 中文 README

**网络安全工作流的通用 Agent 运行框架，以扩展组装能力**

面向网络安全工作流的通用 Agent 框架，模型推理、工具执行、知识、观测与协作均通过统一的扩展生命周期组装，任务与已装扩展决定使用的工具与流程。提供多个入口：cyber-scan（Agent 任务、扫描器、代理路由、浏览器自动化）、cyber-audit（模型主导的源码与二进制审计）、cyber-harness（Web Hub 管理会话、事件与产物）以及最小本地 agent CLI。支持配置 OpenAI/Anthropic 兼容模型端点，提供 GitHub Releases 预编译二进制与 Go 源码构建，可嵌入 Go 应用。使用前需配置模型凭证，且仅限授权目标使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个入口：cyber-scan、cyber-audit、cyber-harness Web Hub、最小本地 agent
- 模型推理/工具/知识/观测/协作经统一扩展生命周期组装
- 支持 OpenAI/Anthropic 兼容模型端点配置（cyber.yaml）
- 单二进制跨平台分发，Go 源码可构建并嵌入应用

## 适用场景

- 对授权目标运行 Agent 驱动的扫描、爬取与被动侦察
- 模型主导的源码与二进制安全审计并收集证据出报告
- Web Hub 集中管理分布式扫描/审计节点的会话与产物

## 场景标签

`网络安全` `Agent 框架` `浏览器自动化` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L13: cyber-harness is a general-purpose agent harness for cyber workflows. Model reasoning, tool execution, knowledge, o
> L50: See Getting started (中文) for installation, PowerShell configuration and a complete first run. The Agent lets the mo

## 星数曲线

```mermaid
xychart-beta
    title "chainreactors/cyber-harness 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 423 --> 544
    line [433, 437, 438, 439, 440, 445, 447, 461, 467, 469, 471, 477, 488, 496, 501, 503, 507, 509, 512, 516, 517, 521, 528, 532, 534]
```

2026-11-26 433 → 2026-12-25 534（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `3482530aa74b` · [字段定义](../../DATASET.md)*
