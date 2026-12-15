# MykhailoDav/Plugin.Maui.AiChat

⭐ 3 · C# · MIT · 推送 2026-12-11 · [GitHub](https://github.com/MykhailoDav/Plugin.Maui.AiChat) · 个人维护

**给 .NET MAUI 开发者的 AI 聊天视图控件库**

一个 .NET MAUI 单视图 AI 聊天控件：接收任何 Microsoft.Extensions.AI 的 IChatClient，以流式 Markdown 渲染回答（含表格、代码块、任务列表），展示工具调用卡片并对需审批的调用弹出 Approve/Reject，会话历史可序列化保存与恢复。支持 Android、iOS、Mac Catalyst 和 Windows，纯托管代码，依赖仅 MAUI、Microsoft.Extensions.AI.Abstractions 和 Markdig，兼容 trimming 与 Native AOT，随包附带 llms.txt 参考文档与示例应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 任意 IChatClient 一行接入，provider 更换不动 UI
- 无闪烁的流式 Markdown 渲染与独立 MarkdownView 控件
- 工具调用卡片与 ApprovalRequiredAIFunction 审批流程
- 会话历史用 AIJsonUtilities 序列化，支持 AOT/trimming

## 适用场景

- 为 MAUI 跨平台应用添加 LLM 聊天界面
- 在移动端展示工具调用并让用户审批执行
- 渲染模型流式输出的 Markdown 内容
- 离线演示或接入 OpenAI 兼容端点做原型验证

## 场景标签

 · 领域:移动/跨平台开发组件

## 证据(README 行号)

> L7: An AI chat for .NET MAUI in one view. Give it any `IChatClient` from
> L11: managed code, with no setup call and no framework to adopt.

## 星数曲线

```mermaid
xychart-beta
    title "MykhailoDav/Plugin.Maui.AiChat 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-15"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-15 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `8f207e61545b` · [字段定义](../../DATASET.md)*
