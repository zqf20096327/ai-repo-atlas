# natchster/glm-acp-agent

⭐ 98 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/natchster/glm-acp-agent) · [官网](https://www.npmjs.com/package/glm-acp-agent) · 个人维护

**让 ACP 兼容 IDE/客户端接入 Z.AI GLM Coding Plan 模型的 agent**

TypeScript 编写的 Agent Client Protocol（ACP）agent，通过 stdio 连接 ACP 兼容的 IDE 或客户端，将 Z.AI GLM Coding Plan 模型（GLM-5.4/5.3/5.3 Flash/5 Turbo/4.7）作为推理核心，流式返回文本与思维链，并提供文件系统、终端、网页等工具调用。仅面向 Coding Plan 端点，不支持通用 Z.AI Open Platform API 计费。支持会话持久化、会话内切换模型、权限模式、上下文压缩、token 用量与配额上报。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整实现 ACP 协议（initialize/session/prompt/cancel/load/fork 等）并通过 stdio 流式输出
- agentic 工具调用循环，默认上限 100 轮，含 10 个内置工具与 MCP 服务器接入（stdio/HTTP）
- 会话持久化到本地目录，支持 load/fork/resume 与会话内切换 GLM 模型
- /goal 跨轮目标机制、上下文压缩、token 用量与 Coding Plan 配额上报

## 适用场景

- 在 ACP 兼容的 IDE 插件或 CLI 中使用 GLM Coding Plan 模型进行编码
- 为支持 ACP 的客户端接入 Z.AI 模型作为后端 agent
- 需要会话恢复、分支与权限控制的 agent 编码工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An Agent Client Protocol (ACP) agent written in TypeScript that uses the **Z.AI / Zhipu AI GLM** model family (GLM-5
> L13: `glm-acp-agent` is intentionally built for the **Z.AI GLM Coding Plan**. It is not a general-purpose Z.AI Open Plat

## 星数曲线

```mermaid
xychart-beta
    title "natchster/glm-acp-agent 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 95 --> 99
    line [96, 97, 96, 97, 98, 98]
```

2026-12-18 96 → 2027-01-02 98（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f5f55171689e` · [字段定义](../../DATASET.md)*
