# The-40-Thieves/reliquary-tc

⭐ 19 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/The-40-Thieves/reliquary-tc) · [官网](https://docs.the40thieves.dev/reliquary-tc) · 组织维护

**为 Obsidian 仓库提供带治理的 MCP 服务器：186 个工具经鉴权与审计访问**

reliquary-tc 是一个面向 Obsidian vault 的 Model Context Protocol 服务器，供人和 agent 访问笔记。所有工具调用经过统一管线：OIDC/JWT 或内置 OAuth 2.1（支持 passkey）鉴权、文件夹级 ACL、只读开关、破坏性操作的人工确认（HITL）以及审计日志。内置全文+向量+图的混合检索与情景记忆层（含衰减与遗忘），记忆存放于 vault 内受同一 ACL 约束。默认只暴露五个工具（3 个发现门面 + search/fetch）。Node ≥24 或 Bun ≥1.1 运行；本地嵌入器为可选安装，无嵌入器时语义检索关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 186 个工具全部经鉴权、ACL、只读开关、HITL 确认与审计日志管线
- 全文、向量、图三路混合检索与 vault 内情景记忆（衰减/遗忘）
- OAuth 2.1 内置服务器（支持 passkey）、OIDC/JWT 等多种鉴权方式
- stdio 与 HTTP 双协议，支持 npx 免安装启动、npm/Docker/.mcpb/独立二进制分发

## 适用场景

- 让 AI agent 在鉴权与审计约束下读写我的 Obsidian 笔记库
- 多 vault 环境下按文件夹配置不同访问权限
- 对笔记库做语义与图谱混合检索
- 远程通过 claude.ai / ChatGPT 访问本地笔记库

## 场景标签

`知识库管理` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: reliquary-tc is a governed, agent-ready Model Context Protocol
> L21: filesystem access to years of notes, every tool call runs through one pipeline — auth, folder
> L23: adds fused retrieval (full-text, vector, graph) and a memory tier — episodes, decay, forgetting —

## 星数曲线

```mermaid
xychart-beta
    title "The-40-Thieves/reliquary-tc 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-17"]
    y-axis "stars" 14 --> 20
    line [15, 17, 18, 19, 19]
```

2026-11-30 15 → 2026-12-17 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d3ab6adf8e41` · [字段定义](../../DATASET.md)*
