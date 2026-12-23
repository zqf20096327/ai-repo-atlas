# openclaw/ask-molty

⭐ 30 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/openclaw/ask-molty) · [官网](https://docs.openclaw.ai) · 组织维护

**OpenClaw 文档站问答机器人：基于文档/源码/GitHub 讨论回答问题**

一个部署在 Cloudflare Worker 上的问答服务，回答关于 OpenClaw 的问题，检索范围包括文档（canonical）、源码（实现依据）与 GitHub issues/PR（讨论与状态证据）。构建流程先用脚本导出只读 JSONL 工作区，Worker 做确定性候选检索后，把命中的文档/源码/GitHub 文件挂载到内存工作区，供模型调用 search_workspace/read_workspace/list_workspace/run_shell 四个工具完成回答，工具循环有四轮上限；run_shell 为只读假实现，仅支持 rg/grep/cat/head/ls/find。部署需要 OPENAI_API_KEY 并通过 OpenClaw ID 做 OIDC 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性候选检索 + JSONL 索引挂载，模型经四工具循环作答
- run_shell 为只读假实现，限制在挂载文件内，无网络与进程执行
- 回答将 GitHub 引用压缩为可读链接
- 通过 OpenClaw ID OIDC 登录，会话按 docs 主机作用域

## 适用场景

- 为 openclaw 文档站提供基于检索的问答入口
- 把文档、源码与 GitHub 讨论统一索引后做客服式答疑
- 需要限制模型只读访问仓库内容的检索问答部署

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: Ask Molty answers questions about OpenClaw using documentation, source code, and GitHub discussions. This repository
> L18: The Worker does deterministic candidate retrieval, mounts the best docs/source/GitHub files into a small in-memory 

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/ask-molty 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-23"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-24 29 → 2026-12-23 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8740b04831c7` · [字段定义](../../DATASET.md)*
