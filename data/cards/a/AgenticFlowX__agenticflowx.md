# AgenticFlowX/agenticflowx

⭐ 19 · TypeScript · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/AgenticFlowX/agenticflowx) · [官网](https://agenticflowx.github.io) · 组织维护

**VS Code 内的 AI 编码扩展：聊天优先，需要时可加规格化流程**

一个 VS Code 扩展，以普通聊天助手形态起步，提供文件上下文引用、右键编辑器操作（解释、审查、生成测试等）与模型切换；当工作需要留痕时，切换到 Spec 模式进行规格驱动开发，按 Dash/Sprint/Full spec 三种规模生成带稳定 ID（FR-N、DES-*）的 spec/design/tasks/journal 文档，含审批门与可追溯链接。另提供可搜索的会话历史、实验性项目画布（Blueprint，默认关闭）与带质量提示的 Markdown 预览。支持 VS Code、VSCodium、Windsurf 等编辑器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Code/Explore/Spec 三模式共享同一聊天框，Explore 强制只读
- 规格文档带稳定 ID 与 @see 回链，支持按序审批与降级机制
- Dash/Sprint/Full spec 三种规格规模可向上拆分（graduate）
- 历史会话可搜索、导出，可复制 recap 移交其他 agent

## 适用场景

- 在 VS Code 里用聊天方式完成日常编码、解释与测试生成
- 为需要留痕的改动生成规格、设计与任务文档并走审批
- 把会话 recap 移交给另一个 agent 或新窗口继续工作

## 场景标签

`AI 助手` `代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L25: AgenticFlowX is a VS Code extension for AI coding that starts as a normal chat assistant and grows structure only w
> L27: Most days, it is chat, file context, right-click editor actions, model switching, and follow-up. When a change need

## 星数曲线

```mermaid
xychart-beta
    title "AgenticFlowX/agenticflowx 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-25 19 → 2026-12-24 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `42985d88f645` · [字段定义](../../DATASET.md)*
