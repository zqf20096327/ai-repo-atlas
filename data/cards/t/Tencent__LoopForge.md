# Tencent/LoopForge

⭐ 7,130 · Go · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Tencent/LoopForge) · [官网](https://loopforge.cn) · 组织维护 · 中文 README

**自托管的编码 Agent 交付工作区：编排 CLI 与人工审批**

团队在其中通过聊天与 Main Bot 交互，或运行可复用的 LOOP 工作流（Agent、脚本、人工审批节点）来完成编码交付。平台调用 CodeBuddy、Codex、Claude Code 等十个编码 Agent CLI 作为执行器，为其提供角色分离、Docker 沙箱、检查点、历史记录与人工审批门。通过 start.sh 拉取 GHCR 镜像部署，含 MySQL 服务，运行在自己基础设施上。默认面向可信团队设计，非多租户隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LOOP 工作流支持 Agent、脚本、人工审批门与子 LOOP 节点，可条件路由与分支汇合
- 十个编码 Agent CLI 作为执行器，每个角色可选各自 CLI 与模型
- Docker 沙箱运行，支持暂停、重试、从任意节点重跑
- 内置 ghcr.io 镜像源校验与南京大学镜像回退机制

## 适用场景

- 团队用编码 Agent 交付代码并保留人工审批环节
- 把验证过的交付方式保存为可复用的 LOOP 模板
- 自托管环境统一管理多个编码 Agent CLI

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L24: **LoopForge** is a self-hosted workspace where your team ships software with coding agents. Describe what you need 
> L26: Coding-agent CLIs do the work: CodeBuddy, Codex, Claude Code, OpenCode, Cursor CLI, Antigravity, Kimi Code, Pi, Dee

## 星数曲线

```mermaid
xychart-beta
    title "Tencent/LoopForge 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5880 --> 7243
    line [5993, 6084, 6135, 6175, 6349, 6106, 6249, 6332, 6377, 6405, 6487, 6582, 6632, 6643, 6664, 6700, 6687, 6718, 6855, 6924, 6948, 6969, 7008, 7056, 7106, 7090, 7130]
```

2026-11-27 5,993 → 2026-12-26 7,130（+1,137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1e7f6148083e` · [字段定义](../../DATASET.md)*
