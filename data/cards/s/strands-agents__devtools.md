# strands-agents/devtools

⭐ 98 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/strands-agents/devtools) · [官网](https://strandsagents.com) · 组织维护

**为 Strands Agents 组织提供复用 CI/CD 工作流与共享工具**

Strands Agents 组织内部的共享仓库，集中放置跨项目复用的 GitHub Actions 与工作流，覆盖构建、测试、发布等 CI/CD 环节，并收纳多个仓库共用的脚本与工具。提供的 Actions 包括基于 LLM 的 issue 自动打标、工作流触发权限检查，以及在工作流中运行 Strands agent / Strands Factory agent 的入口；另含 strands-factory——可部署到自有 AWS 账户的自主维护 agent 参考架构。采用 Apache-2.0 许可，无面向终端用户的安装步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供可复用的构建/测试/发布 CI/CD 工作流
- issue-labeler：用 LLM 分类 issue 并按白名单打标签
- strands-command / strands-factory action：在 GitHub Actions 中运行 Strands agent，支持 OIDC 认证
- strands-factory：部署到自有 AWS 账户的自主维护 agent 参考架构

## 适用场景

- 为 Strands Agents 系列仓库统一 CI/CD 流程
- 在 GitHub 工作流中自动为 issue 分类打标
- 在 GitHub Actions 中运行 Strands agent 完成自动化任务

## 场景标签

 · 领域:开发者工具/CI-CD

## 证据(README 行号)

> L11: This repository contains common GitHub workflows, actions, and shared tooling used across the Strands Agents organi
> L17: - **GitHub Actions & Workflows**: Reusable CI/CD workflows for building, testing, and releasing Strands Agents proj
> L26: |`strands-command`|Run a Strands agent in GitHub Actions|

## 星数曲线

```mermaid
xychart-beta
    title "strands-agents/devtools 星数(近 21 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 10 --> 106
    line [18, 19, 44, 58, 63, 65, 67, 73, 74, 78, 79, 84, 86, 87, 88, 89, 90, 94, 95, 96, 98]
```

2026-12-01 18 → 2026-12-30 98（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `c2b11b42bbad` · [字段定义](../../DATASET.md)*
