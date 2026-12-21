# HolobiomicsLab/asb-skill-collections

⭐ 20 · Python · Apache-2.0 · 推送 2026-11-16 · [GitHub](https://github.com/HolobiomicsLab/asb-skill-collections) · [官网](https://holobiomicslab.github.io/asb-skill-collections/) · 组织维护

**面向科研 AI agent 的证据锚定技能与软件工具记录库**

由 AgenticScienceBuilder 流水线从已发表方法论文及其公开代码仓库提炼的技能集合：每条技能为 AI agent 可读取执行的简短流程，附原文证据锚点、EDAM 注解，并通过许可与 PII 检查后发布。注册表覆盖十个领域（代谢组学、基因组学、蛋白质组学等），已发布版本存档于 Zenodo。本仓库提供 asbb 命令行工具（fetch/search/install）、collections.yaml 注册表与社区治理文件；技能可通过 Claude Code/Codex CLI 插件市场安装，检索离线运行、无需 API key。asbb 未发布到 PyPI，需从本仓库源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十个领域的技能集合，代谢组学 v3 含 11,830 条技能、1,989 条工具记录、20 条工作流
- 每条技能锚定论文/仓库原文证据，附许可与 PII 检查
- asbb search 离线检索无需 API key；支持 MCP 服务器与共享版本化选择器
- 支持 Claude Code/Codex CLI 插件市场安装及 OpenCode/Mistral Vibe 托管安装

## 适用场景

- 为组学科研 agent 查找来自方法论文的可执行实验流程
- 检索特定技术（如 LC-MS/MS 注释）对应的软件工具与步骤
- 对技能中的参数或阈值回溯核对原始论文表述

## 场景标签

`科研工具` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L12: A skill is a short procedure that an AI agent can read and follow. The
> L18: repository is the public registry of those collections. It holds the install and
> L19: search tooling, the governance of the community that curates them, and the

## 星数曲线

```mermaid
xychart-beta
    title "HolobiomicsLab/asb-skill-collections 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-21"]
    y-axis "stars" 15 --> 21
    line [16, 17, 18, 20, 20]
```

2026-11-22 16 → 2026-12-21 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `289e5aee563d` · [字段定义](../../DATASET.md)*
