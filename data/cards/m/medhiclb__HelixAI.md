# medhiclb/HelixAI

⭐ 47 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/medhiclb/HelixAI) · [官网](https://helix-agence.fr) · 个人维护

**面向团队的自托管开源 AI 工作台：本地模型聊天、知识库与微调**

一个桌面/服务器端开源应用（AGPL-3.0），将本地模型聊天、RAG 知识库、Agent、编码代理（基于 OpenCode）与基于问答示例的模型微调（Apple Silicon 上经 MLX）集成在一处。默认经 LM Studio 引擎在本地运行模型，仅在用户自行填入云厂商 API key 时才访问云端。提供 macOS/Windows/Linux 安装包及 Docker 服务器部署，内置 8 个通用与 20 个行业业务工具套件，支持账号、群组、两步验证、审计日志与静态加密。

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

- 默认本地运行：通过 LM Studio 引擎按机器内存自动选装模型
- 带引用来源的本地知识库（RAG）与按组共享的权限控制
- 常驻 Agent 支持定时任务、运行报告与人工审批门
- 内置编码代理 Helix Code（含 VS Code 扩展与 helix 命令行）

## 适用场景

- 团队在企业内部署自己的 AI 工作台，文档不出内网
- 基于公司文档建立带来源引用的知识库问答
- 用问答示例微调小模型并直接在聊天中使用
- 为律师、医生、会计等职业一键安装业务工具套件

## 场景标签

`AI 助手` `RAG` `文档问答` `微调` · 领域:对话与助手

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `f39fe1ebbabe` · [字段定义](../../DATASET.md)*
