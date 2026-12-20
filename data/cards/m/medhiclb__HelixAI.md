# medhiclb/HelixAI

⭐ 46 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/medhiclb/HelixAI) · [官网](https://helix-agence.fr) · 个人维护 · 中文 README

**自托管本地 AI 工作台：聊天、知识库、Agent 与微调**

开源自托管桌面应用（AGPL-3.0），面向希望数据留在本地的团队与组织。默认通过 LM Studio 引擎在本机运行模型，仅在用户自行填入 API key 时连接云服务商。功能覆盖文档知识库（RAG 带引用）、常驻定时 Agent（改动需人工审批）、基于 OpenCode 的编码 Agent（含 VS Code 扩展与终端 CLI）、模型对比与投票排行、以及应用内微调（MLX，Apple Silicon）。提供 8 个通用与 20 个行业业务工具包，支持账号、分组、2FA 与审计日志。macOS/Windows/Linux 提供安装包，服务器可 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认本地运行模型，经 LM Studio 引擎按机器内存自动选型，云模型需自备 API key
- 知识库（RAG）在本机索引文档，回答附引用出处并按权限隔离
- 常驻 Agent 支持定时任务、运行报告与变更审批门控
- 应用内微调（MLX，Apple Silicon）并可与原模型对比

## 适用场景

- 在组织内网部署团队共享的 AI 助手，文档不出本地
- 让文档知识库回答问题并标注来源
- 用定时 Agent 执行周期性业务流程并保留运行报告
- 用问答样本微调小模型学习企业内部知识

## 场景标签

`编码 Agent` `AI 助手` `RAG` `微调` · 领域:编码与开发

## 证据(README 行号)

> L5:  Your own AI workspace, on your own machines.
> L43: - **Local by default.** Models run on your machine or on your organisation's server, through
> L190: - **Knowledge bases (RAG)**: gather documents, the instance indexes them on the machine, and

## 星数曲线

```mermaid
xychart-beta
    title "medhiclb/HelixAI 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-18", "2026-12-20"]
    y-axis "stars" 37 --> 47
    line [39, 38, 39, 40, 41, 44, 46, 46]
```

2026-11-21 39 → 2026-12-20 46（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `eea876a1bab3` · [字段定义](../../DATASET.md)*
