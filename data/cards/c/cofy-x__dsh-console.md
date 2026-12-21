# cofy-x/dsh-console

⭐ 21 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/cofy-x/dsh-console) · [官网](https://dsh-console.cofy-x.space) · 个人维护 · 中文 README

**面向 DeepSeek Harness 的键盘优先终端 TUI 工作台**

DSH Console 是 DSH-native 的终端界面层：通过 React/Ink 提供流式多轮对话、工具调用与审批流、计划与子 Agent 视图、持久化会话的检索/续接/派生，以及本地 shell 模式。它自身不管理模型、凭据与会话数据，这些由 DeepSeek Harness（DSH）负责，Console 仅提供启动器与展示适配器。需 Node.js 24+ 与 pnpm，安装命令将 DSH 与 Console 成对固定版本；当前为公开预发布版，UI 与命令细节可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 持久化会话：搜索、预览、重命名、续接与派生 fork，由 DSH JSONL 日志作为事实来源
- DSH 工具调用、结果、审批与 /tools、/skills 目录的终端呈现
- 按 /preset 组合每会话 Agent，支持确定性恢复
- 图像输入经 DSH attachment service 准入，支持 @path 与剪贴板

## 适用场景

- 在终端里用 DSH 运行多轮 Agent 任务并审批工具调用
- 恢复或派生此前工作目录下的 DSH 会话继续工作
- 在嵌入式终端（如 Orca）或普通 PTY 中操作 Agent 工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: DSH Console is a keyboard-first, DSH-native terminal workbench for DeepSeek Harness. It combines durable sessions, s
> L95: DeepSeek Harness owns agent execution, models, provider settings and credentials, sessions, tools, approvals, attac

## 星数曲线

```mermaid
xychart-beta
    title "cofy-x/dsh-console 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-22 21 → 2026-12-21 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d14c9a5c34f5` · [字段定义](../../DATASET.md)*
