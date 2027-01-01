# medhiclb/HelixAI

⭐ 47 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/medhiclb/HelixAI) · [官网](https://helix-agence.fr) · 组织维护 · 中文 README

**自托管 AI 工作台：本地模型聊天、知识库、代理与微调**

AGPL-3.0 的开源桌面应用（另可 Docker 部署于服务器），为希望数据留在本地的团队/组织提供聊天、代理、编码、知识库与微调功能。默认通过 LM Studio 引擎运行本地模型，仅当用户自行填入云厂商 API key 才走云端；首次启动自动安装引擎与适配机器内存的模型。提供 RAG 知识库、定时任务代理、编码代理 Helix Code、28 类业务工具包及双因素认证、审计日志等团队功能。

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

- 本地模型优先：通过 LM Studio 引擎按机器内存自动选装开源模型
- 知识库（RAG）回答附带引文出处，按组共享并控制可见性
- 从应用内微调小模型（Apple Silicon 上经 MLX）并对比原模型
- Helix Code 编码代理，支持桌面应用、VS Code 扩展与命令行

## 适用场景

- 在本地或自有服务器上与公司文档问答并保留引文来源
- 搭建定时执行任务并生成报告、改动需人工审批的常驻代理
- 用问答样例微调企业专属小模型后在聊天中使用

## 场景标签

`AI 助手` `文档问答` `编码 Agent` `微调` · 领域:编码与开发

## 证据(README 行号)

> L5:  Your own AI workspace, on your own machines.
> L43: - **Local by default.** Models run on your machine or on your organisation's server, through
> L190: - **Knowledge bases (RAG)**: gather documents, the instance indexes them on the machine, and

## 星数曲线

```mermaid
xychart-beta
    title "medhiclb/HelixAI 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 40 --> 48
    line [41, 44, 46, 47, 47]
```

2026-12-03 41 → 2027-01-01 47（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `57b45edee808` · [字段定义](../../DATASET.md)*
