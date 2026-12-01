# ling-stack-org/ling-stack

⭐ 985 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/ling-stack-org/ling-stack) · 组织维护 · 中文 README

**为多模型 AI 协作者提供本地工作区的桌面/CLI 工作台**

本地优先的 AI 协作工作区：通过共享的 Model Workbench 接入多家模型服务，在项目频道中为 AI 队友分配模型与工具，并对消息、工具调用、审批和产物进行审查。工作区状态、会话历史与运行证据存储在本地，API key 保存在本地工作区存储。提供 Web UI、本地 daemon 与 CLI 三个入口（source-first alpha），Electron 桌面版为开发预览；跨平台桌面构建有额外要求（macOS 需 Xcode/Swift，Windows Office 驱动需 .NET 8 SDK）。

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

- 通过 Model Workbench 接入 OpenAI、Anthropic、Volcengine Ark、DeepSeek 兼容端点、MiniMax、GLM 及 OpenAI 兼容中转
- 项目频道中为 AI 队友分配模型与工具，审批工具调用并留存运行证据
- MCP 与 Plugin Manager 提供显式工具分配、激活与审批边界
- 界面提供 55 种语言/地区选项，界面语言与 AI 回复语言可分别配置

## 适用场景

- 将多个 AI 模型的对话、附件与回复集中在同一工作区管理
- 在项目频道中让多个 AI 队友协作并审查其工具调用与产物
- 配置具备能力的 Provider 后集中管理图像与视频生成任务

## 场景标签

`多智能体` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L63: and want to keep their work in one place. It connects OpenAI, Anthropic, Volcengine Ark,
> L79: - **Work with AI teammates.** Assign models and tools in a project channel.
> L170: |MCP and Plugin Manager|Explicit tool assignment, activation, and approval boundaries|

## 星数曲线

```mermaid
xychart-beta
    title "ling-stack-org/ling-stack 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-18", "2026-11-29", "2026-12-01"]
    y-axis "stars" 977 --> 1005
    line [996, 992, 1003, 979, 980, 981, 983, 985, 985]
```

2026-10-29 996 → 2026-12-01 985（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 low · 依据 README sha `bced21780395` · [字段定义](../../DATASET.md)*
