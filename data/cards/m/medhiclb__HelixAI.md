# medhiclb/HelixAI

⭐ 46 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/medhiclb/HelixAI) · [官网](https://helix-agence.fr) · 组织维护

**面向团队的自托管本地 AI 工作台：文档问答、Agent、编码与微调**

开源（AGPL-3.0）桌面应用，可在 macOS/Windows/Linux 单机运行，也可通过 Docker 部署到组织服务器供团队浏览器访问。核心机制：默认通过 LM Studio 引擎在本地运行模型，仅在用户自行填入 API key 后才接入云模型；内置 RAG 知识库、可定时运行的 Agent（带审批门）、编码 Agent Helix Code、本地 Whisper 听写与图像/视频生成、Apple Silicon 上的 MLX 微调，以及面向八类业务与二十类职业的现成工具包。提供账号、分组、双因素认证与审计日志。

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

- 本地优先：模型经 LM Studio 引擎在本机运行，无 key 不出网
- 知识库 RAG 答案引用原文段落，按组共享并做权限隔离
- 带审批门的常驻 Agent、业务工具包与编码 Agent Helix Code（含 VS Code 扩展与 CLI）
- 应用内 MLX 微调小模型并对比原模型

## 适用场景

- 在组织内网部署一个团队共享的 AI 问答与知识库实例
- 让 Agent 定时执行任务并生成报告，改动需人工批准
- 用公司问答示例微调小模型并在聊天中使用
- 在项目文件夹上运行编码助手并查看任务/文件编辑面板

## 场景标签

`编码 Agent` `AI 助手` `文档问答` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L6:  Chat, agents, coding, knowledge bases and fine-tuning in one open-source desktop app,
> L43: - **Local by default.** Models run on your machine or on your organisation's server, through
> L190: - **Knowledge bases (RAG)**: gather documents, the instance indexes them on the machine, and

## 星数曲线

```mermaid
xychart-beta
    title "medhiclb/HelixAI 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-18", "2026-12-23"]
    y-axis "stars" 38 --> 47
    line [39, 40, 41, 44, 46, 46]
```

2026-11-24 39 → 2026-12-23 46（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `13531d466382` · [字段定义](../../DATASET.md)*
