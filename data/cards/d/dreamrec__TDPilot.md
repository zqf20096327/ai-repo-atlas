# dreamrec/TDPilot

⭐ 18 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/dreamrec/TDPilot) · [官网](https://github.com/dreamrec/TDPilot/releases/latest) · 个人维护

**用 MCP 客户端构建与调试 TouchDesigner 补丁的本地桥接服务器**

TDPilot 通过 MCP 协议将 Codex、Claude Code、Claude Desktop、Cursor 等客户端连接到正在运行的 TouchDesigner 工程，提供 114 个工具覆盖检查节点、创建/连接/改参、事务执行与回滚、截图与流式验证等环节；本地运行，支持全量/inspect/build 三种工具档位，附带 664 卡审查算子图谱与技术记忆库。需 TouchDesigner 与 Python 3.11+，通过 release 包或 Git 源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 114 个 MCP 工具：检查、连线、改参、截图验证、快照回滚
- 带预检、快照、回滚与校验的事务式执行
- 664 卡审查算子图谱与确定性规划工作流
- full/inspect/build 三种工具档位可配置

## 适用场景

- 让 AI 助手在实时会话中搭建与调试 TouchDesigner 视觉网络
- 追踪黑帧等渲染问题并验证输出图像
- 用快照与回滚安全地试验补丁改动

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: TDPilot connects your AI assistant to a running **TouchDesigner** project. Ask it to wire an audio envelope to a vis
> L10: The bridge runs locally and works with Codex, Claude Code, Claude Desktop, Cursor, and other Model Context Protocol
> L82: You don't need all 114 tools. Start with these and expand as needed:

## 星数曲线

```mermaid
xychart-beta
    title "dreamrec/TDPilot 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-18", "2026-12-21"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-22 17 → 2026-12-21 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `af7d18d8c0ac` · [字段定义](../../DATASET.md)*
