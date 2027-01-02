# natchster/glm-acp-agent

⭐ 98 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/natchster/glm-acp-agent) · [官网](https://www.npmjs.com/package/glm-acp-agent) · 个人维护

**面向 ACP 兼容 IDE/客户端的 GLM Coding Plan 编程 agent**

以 TypeScript 实现的 Agent Client Protocol（ACP）agent，通过 stdio 连接任意 ACP 兼容 IDE 或客户端，以 Z.AI / 智谱 GLM 模型家族为推理核心。实现 initialize、session/prompt、session/load、session/fork 等 ACP 方法，支持流式输出、思考链展示、函数调用循环（默认 100 轮上限）、会话持久化、会话内模型切换与三种权限模式。仅面向 Z.AI GLM Coding Plan 端点，不支持通用 Z.AI Open Platform API；运行需要 api.z.ai 网络访问与 PATH 上的 npx（用于启动 Vision MCP）。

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

- 完整实现 ACP 协议方法与通知，通过 stdio 与 IDE/客户端通信
- 流式输出与 GLM reasoning_content 思考链转发
- 十个内置工具，覆盖文件系统、终端与 Web（Coding Plan 兼容 MCP 端点）
- 会话持久化、fork/resume 与 /goal 跨回合目标机制

## 适用场景

- 在支持 ACP 的 IDE 中接入 GLM Coding Plan 模型进行编程协作
- 为自研 ACP 客户端提供一个协议合规的 agent 后端
- 需要会话保存、分支恢复与权限分级控制的 agent 工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An Agent Client Protocol (ACP) agent written in TypeScript that uses the **Z.AI / Zhipu AI GLM** model family (GLM-5
> L13: `glm-acp-agent` is intentionally built for the **Z.AI GLM Coding Plan**. It is not a general-purpose Z.AI Open Plat
> L27: - **Full ACP compliance** – implements `initialize`, `authenticate`, `session/new`, `session/set_mode`, `session/pr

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `23fcf0d748b9` · [字段定义](../../DATASET.md)*
