# ling-stack-org/ling-stack

⭐ 985 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ling-stack-org/ling-stack) · 组织维护 · 中文 README

**本地优先的多模型 AI 队友工作区，集中管理对话与工具审批**

以本地守护进程 + Web UI + CLI 形式运行的工作区：通过共享 Model Workbench 接入 OpenAI、Anthropic、火山引擎 Ark、DeepSeek 兼容端点、MiniMax、GLM 及 OpenAI 兼容中转，用户自带 API key。支持单模型对话、项目频道中的 AI 队友协作（分配模型与工具，消息、工具活动、审批与产物留痕）、图像与视频生成任务管理。工作区状态、会话历史存于本地 SQLite；工具访问与权限需显式审批。当前为 source-first alpha，桌面版为开发预览，签名安装包尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Model Workbench 统一接入多家模型服务商与 OpenAI 兼容中转
- 项目频道内 AI 队友的消息、工具调用与审批留痕
- 工作区状态与会话历史本地存储于 .ling-stack/（SQLite）
- 55 种界面语言选项，界面与 AI 回复语言可分别配置

## 适用场景

- 在统一工作区同时使用多家模型的 API key 进行开发协作
- 在项目频道里让多个 AI 队友分工评审并汇总结论
- 需要工具调用显式审批与本地留痕的 agent 工作流

## 场景标签

`多智能体` `视频生成` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L63: and want to keep their work in one place. It connects OpenAI, Anthropic, Volcengine Ark,
> L67: Workspace state, conversation history, and run evidence are stored locally. Requests
> L170: |MCP and Plugin Manager|Explicit tool assignment, activation, and approval boundaries|

## 星数曲线

```mermaid
xychart-beta
    title "ling-stack-org/ling-stack 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-18", "2026-11-29"]
    y-axis "stars" 977 --> 1005
    line [996, 992, 1003, 979, 980, 981, 983, 985]
```

2026-10-27 996 → 2026-11-29 985（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `80ed91f98356` · [字段定义](../../DATASET.md)*
