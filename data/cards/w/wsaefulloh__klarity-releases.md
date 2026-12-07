# wsaefulloh/klarity-releases

⭐ 3 · 推送 2026-12-04 · [GitHub](https://github.com/wsaefulloh/klarity-releases) · 个人维护

**本地优先的预编码桌面工作台：需求规格、流程图与影响分析**

面向 macOS 与 Windows 的本地优先桌面应用，将原始需求（文本/PDF/Markdown/Excel）与本地 Git 仓库上下文转换为结构化 requirement.md（含 Mermaid 流程图）与 blueprint.md（含影响分析、风险等级、工作量估算与实施步骤）。采用 4 步预编码工作流，文档经 AI 聊天逐步修订并带版本回滚。数据存于本地 SQLite；使用前须在设置中配置至少一个 AI 提供方（本地 CLI 或本地 LLM 服务器）。通过 Releases 页下载安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从需求文本与 Git 仓库上下文生成 requirement.md 与 blueprint.md
- 自动渲染 Mermaid 流程图与架构/影响图，含风险徽标与工作量分级（S/M/L/XL）
- 支持 4 类 AI 提供方接入，含 Test Connection 与超时配置（默认 300s，上限 1800s）
- 版本化修订（v1/v2…）与从 Blueprint 回退到 Requirement 的回滚机制

## 适用场景

- 动手写代码前生成需求规格与实施蓝图
- 评估改动的影响范围、涉及文件与风险等级
- 把生成的 blueprint.md 移交给 issue 跟踪器或编码 agent
- 本地代码不出机器的前提下完成需求梳理（Local-First 存储）

## 场景标签

`代码生成` `AI 助手` `文档解析` · 领域:编码与开发

## 证据(README 行号)

> L10: **Klarity** is a local-first, pre-code desktop workspace for **macOS** and **Windows**. It turns raw requirements (
> L30: Before creating your first specification, open **Settings** (gear icon in the top-right bar) and configure at least
> L36: |**Ollama**|Point to your local Ollama server (default `http://localhost:11434`) and choose a model (e.g. `qwen2.5-

## 星数曲线

```mermaid
xychart-beta
    title "wsaefulloh/klarity-releases 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `912ce0680340` · [字段定义](../../DATASET.md)*
