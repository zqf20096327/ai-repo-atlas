# NVIDIA/NeMo-Agent-Toolkit-UI

⭐ 110 · TypeScript · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/NVIDIA/NeMo-Agent-Toolkit-UI) · 组织维护

**为 NeMo Agent Toolkit 工作流提供 Web 聊天界面**

NVIDIA NeMo Agent Toolkit 的官方前端 UI，以 Web 应用形式与 NeMo Agent Toolkit 的 agent 工作流交互。功能包括流式响应、Human-in-the-Loop 工作流支持、WebSocket 与 HTTP 双通道通信、聊天记录持久化、中间推理步骤可视化、欢迎消息与提示建议自定义。基于 chatbot-ui 与 chatbot-ollama 的成果构建，通过环境变量统一配置代理架构。要求后端已安装 NeMo Agent Toolkit，Node.js v22+ 或 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HTTP/REST 与 WebSocket 双通信模式，支持流式与非流式响应
- Human-in-the-Loop 工作流支持（WebSocket 模式必需）
- 中间推理步骤与实时数据流的可视化
- 统一代理架构，全部通过环境变量配置

## 适用场景

- 为 NeMo Agent Toolkit 的 agent 工作流搭建聊天界面
- 在对话中人工介入 agent 执行过程（HITL）
- 查看 agent 的中间推理步骤与多流实时数据

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12: This is the official frontend user interface component for NeMo Agent Toolkit, an open-source library for building 
> L33: - NeMo Agent Toolkit installed and configured
> L26: - 🔌 WebSocket and HTTP API integration

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/NeMo-Agent-Toolkit-UI 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-26", "2026-12-09"]
    y-axis "stars" 108 --> 111
    line [109, 110, 110]
```

2026-11-08 109 → 2026-12-09 110（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `509f95317a6c` · [字段定义](../../DATASET.md)*
