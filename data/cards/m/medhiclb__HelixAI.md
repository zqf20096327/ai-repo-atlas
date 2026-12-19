# medhiclb/HelixAI

⭐ 46 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/medhiclb/HelixAI) · [官网](https://helix-agence.fr) · 组织维护

**自托管本地 AI 工作台：本地模型聊天、知识库、Agent 与微调**

开源（AGPL-3.0）桌面应用，面向需要在本地保存文档与对话的团队和组织。核心机制：默认通过 LM Studio 引擎在本机运行开源模型并按机器内存自动选型；云模型仅在用户自行填入 API key 时接入。功能覆盖知识库 RAG（回答附出处、按组权限）、常驻 Agent 定时任务（变更操作需人工审批）、编码 Agent Helix Code（基于 OpenCode，含 VS Code 扩展与 CLI）、基于问答样本的小模型微调（MLX/Apple Silicon）、模型比价与 arena 投票。支持 Docker 服务器部署，团队经浏览器访问；提供 28 个面向行业与职能的即装业务工具包。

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

- 默认本地运行，按机器内存自动选择并安装适配的开源模型
- 知识库 RAG 在本机索引文档，回答引用出处并按组控制可见性
- 常驻 Agent 定时执行任务并生成报告，变更类操作需审批
- 从应用内用问答样本微调小模型（MLX，Apple Silicon）

## 适用场景

- 团队在自有服务器部署 AI 工作台，文档不出内网
- 为报价、发票、客户邮件等业务场景一键安装现成 Agent 工具包
- 在聊天中基于公司知识库提问并获得带出处引用的回答
- 用公司问答样本微调小模型并直接在聊天中使用

## 场景标签

`AI 助手` `RAG` `编码 Agent` `微调` · 领域:编码与开发

## 证据(README 行号)

> L43: - **Local by default.** Models run on your machine or on your organisation's server, through
> L155: - **Chat** with local models **picked for each machine**: Helix AI installs the best-rated open
> L190: - **Knowledge bases (RAG)**: gather documents, the instance indexes them on the machine, and

## 星数曲线

```mermaid
xychart-beta
    title "medhiclb/HelixAI 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-18", "2026-12-19"]
    y-axis "stars" 37 --> 47
    line [39, 38, 39, 40, 41, 44, 46, 46]
```

2026-11-20 39 → 2026-12-19 46（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `90b5283d133b` · [字段定义](../../DATASET.md)*
