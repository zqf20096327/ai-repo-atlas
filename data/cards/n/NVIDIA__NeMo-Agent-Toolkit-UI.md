# NVIDIA/NeMo-Agent-Toolkit-UI

⭐ 110 · TypeScript · NOASSERTION · 推送 2026-11-23 · [GitHub](https://github.com/NVIDIA/NeMo-Agent-Toolkit-UI) · 组织维护

**为 NeMo Agent Toolkit 工作流提供网页聊天界面的前端应用**

NVIDIA NeMo Agent Toolkit 的官方前端 UI 组件，以 Web 应用形式连接并交互 NeMo Agent Toolkit 工作流。基于 chatbot-ui 与 chatbot-ollama 的代码构建，提供流式响应、Human-in-the-Loop 工作流支持、中间推理步骤展示、聊天历史持久化与可定制欢迎语/提示建议。通过 HTTP/REST 或 WebSocket 两种协议与后端通信，后端地址、工作流名称等功能均经环境变量配置，支持本地 npm 运行与 Docker 部署。需先行安装并配置 NeMo Agent Toolkit 后端方可使用。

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

- 支持 HTTP/REST 与 WebSocket 双通信模式，WebSocket 为 HITL 工作流必需
- 展示 agent 中间推理步骤，支持流式与非流式端点（OpenAI Chat Completions 兼容）
- 环境变量统一配置：欢迎语、提示建议、功能开关、OAuth 登录模式等
- 提供 Docker 镜像构建与部署路径

## 适用场景

- 为已部署的 NeMo Agent Toolkit 工作流提供网页聊天入口
- 调试并可视化 agent 的分步推理与工具调用过程
- 运行需要人工介入确认的 HITL 交互式工作流

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L6: This is the official frontend user interface component for NeMo Agent Toolkit, an open-source library for building A
> L20: - 🔌 WebSocket and HTTP API integration

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/NeMo-Agent-Toolkit-UI 星数(近 6 点)"
    x-axis ["2026-10-26", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-29"]
    y-axis "stars" 108 --> 111
    line [110, 109, 110, 109, 110, 110]
```

2026-10-26 110 → 2026-11-29 110（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `0ec1ae92a2c0` · [字段定义](../../DATASET.md)*
