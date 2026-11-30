# stefandevo/glm-acp-agent

⭐ 84 · TypeScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/stefandevo/glm-acp-agent) · [官网](https://www.npmjs.com/package/glm-acp-agent) · 个人维护 · 中文 README

**面向 ACP 客户端的 TypeScript agent，以 GLM Coding Plan 模型为推理核心**

实现 Agent Client Protocol 的 TypeScript agent，通过 stdio 连接任意兼容 ACP 的 IDE 或客户端，实时流式返回 GLM 模型的文本与推理 token。专为 Z.AI GLM Coding Plan 构建（默认使用 Coding Plan 端点），支持工具调用循环（默认上限 100 轮）、会话持久化/分叉/恢复、会话内切换模型、三种权限模式、图像输入、上下文压缩、token 用量上报与 /goal 跨轮目标机制；内置 10 个工具，可操作文件系统、终端与网页。需要网络访问 api.z.ai 及 PATH 上的 npx。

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

- 完整实现 ACP 会话方法集（initialize/prompt/cancel/load/fork/resume 等）并推送状态通知
- 工具调用 agentic 循环，可配置轮数上限，thinking 模式以 agent_thought_chunk 输出推理链
- 会话持久化到本地目录，支持 load/fork/resume；/usage 查询 Coding Plan 配额
- 图像输入按模型分别走 Coding Plan 原生视觉或 Z.AI Vision MCP（@z_ai/mcp-server）

## 适用场景

- 在兼容 ACP 的 IDE 插件中接入 GLM Coding Plan 模型做编码助手
- 为 ACP 客户端提供带权限控制与会话管理的 coding agent 后端
- 需要会话分叉、恢复与上下文压缩的长对话编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An Agent Client Protocol (ACP) agent written in TypeScript that uses the **Z.AI / Zhipu AI GLM** model family (GLM-5
> L13: `glm-acp-agent` is intentionally built for the **Z.AI GLM Coding Plan**. It is not a general-purpose Z.AI Open Plat
> L55: The agent process needs network access to `api.z.ai` for chat completions and Web MCP, plus `npx` available on `PAT

## 星数曲线

```mermaid
xychart-beta
    title "stefandevo/glm-acp-agent 星数(近 13 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 68 --> 85
    line [70, 69, 70, 72, 69, 77, 78, 79, 80, 81, 83, 84, 84]
```

2026-10-28 70 → 2026-11-30 84（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a7750eb19e00` · [字段定义](../../DATASET.md)*
