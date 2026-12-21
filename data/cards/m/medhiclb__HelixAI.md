# medhiclb/HelixAI

⭐ 46 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/medhiclb/HelixAI) · [官网](https://helix-agence.fr) · 个人维护 · 中文 README

**自托管的本地 AI 工作台：聊天、知识库、代理与微调**

一个开源自托管桌面应用（AGPL-3.0），将本地模型聊天、RAG 知识库、常驻代理、编码代理（Helix Code）、文档编辑、深度研究与微调集成在一起。默认通过 LM Studio 引擎在本机运行模型，无云密钥时数据不出本机；接入云 API key 后可用云模型。提供 macOS/Windows/Linux 安装包与 Docker 服务器部署，面向需要在本地保存文档与对话的团队和组织，内置账户、分组、双因素认证与审计日志。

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

- 默认本地运行：自动安装 LM Studio 引擎并按机器内存匹配模型
- 知识库 RAG 在本机索引文档，回答附引用出处
- 常驻代理支持定时任务，变更操作需人工批准
- 应用内微调：用问答示例训练小模型（MLX，Apple Silicon）

## 适用场景

- 团队在服务器上自建不外流的 AI 问答与知识库
- 用代理定时执行业务任务并生成运行报告
- 在本地对文档提问并获得带引用的回答
- 用企业问答示例微调专属小模型

## 场景标签

`编码 Agent` `AI 助手` `RAG` `微调` · 领域:编码与开发

## 证据(README 行号)

> L5:  Your own AI workspace, on your own machines.
> L6:  Chat, agents, coding, knowledge bases and fine-tuning in one open-source desktop app,
> L43: - **Local by default.** Models run on your machine or on your organisation's server, through
> L155: - **Chat** with local models **picked for each machine**: Helix AI installs the best-rated open

## 星数曲线

```mermaid
xychart-beta
    title "medhiclb/HelixAI 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-18", "2026-12-21"]
    y-axis "stars" 37 --> 47
    line [38, 39, 40, 41, 44, 46, 46]
```

2026-11-22 38 → 2026-12-21 46（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `f5645d09f346` · [字段定义](../../DATASET.md)*
