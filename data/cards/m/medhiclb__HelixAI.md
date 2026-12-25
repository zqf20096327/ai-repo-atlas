# medhiclb/HelixAI

⭐ 46 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/medhiclb/HelixAI) · [官网](https://helix-agence.fr) · 个人维护

**本地部署的开源 AI 工作台：聊天、知识库、Agent 与微调一体**

面向需要在自有机器上保管文档与对话的团队与组织的桌面应用（macOS/Windows/Linux，亦可 Docker 部署到服务器供浏览器访问）。默认通过自动安装的 LM Studio 引擎运行本地模型，仅在用户自行接入 API key 时才使用云模型；提供带引用出处的 RAG 知识库、定时任务的常驻 Agent（变更需人工审批）、基于 OpenCode 的编码 Agent Helix Code（含 VS Code 扩展与 CLI）、基于问答样本的小模型微调（Apple Silicon 上经 MLX）、企业业务工具包与连接器（邮件/Drive/Slack/Notion/MCP，带审批门）。AGPL-3.0，无账号、无遥测。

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

- 默认本地模型运行，自动安装 LM Studio 无头引擎并按机器内存选模型
- RAG 知识库：本地索引、答案附引用段落、按组权限可见
- 常驻 Agent 定时任务并留存运行报告，变更操作需审批
- 应用内微调小模型（MLX，Apple Silicon）并直接用于聊天

## 适用场景

- 团队/组织在自有服务器上部署 AI 工作台供全员浏览器使用
- 把公司文档建成本地知识库，回答带出处
- 给医生/律师/建筑师等行业一键装现成业务工具包写草稿
- 在本地对开源模型做微调并对比使用

## 场景标签

`AI 助手` `RAG` `知识库管理` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6:  Chat, agents, coding, knowledge bases and fine-tuning in one open-source desktop app,
> L43: - **Local by default.** Models run on your machine or on your organisation's server, through
> L190: - **Knowledge bases (RAG)**: gather documents, the instance indexes them on the machine, and

## 星数曲线

```mermaid
xychart-beta
    title "medhiclb/HelixAI 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-18", "2026-12-25"]
    y-axis "stars" 38 --> 47
    line [39, 40, 41, 44, 46, 46]
```

2026-11-26 39 → 2026-12-25 46（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `7c01f4fe04df` · [字段定义](../../DATASET.md)*
