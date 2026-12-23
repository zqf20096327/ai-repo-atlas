# YoMosa2009/Axiom

⭐ 28 · C# · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/YoMosa2009/Axiom) · [官网](https://yomosa2009.github.io/Axiom/) · 个人维护

**Windows 本地 AI 工作台：本地/自建/云端模型与可撤销文件 Agent**

面向 Windows 用户的原生桌面 AI 工作区，用 C# 与 WPF 构建（.NET 10，无 Electron）。用户可选择本地 GGUF 模型（llama.cpp）、自有 OpenAI 兼容服务器或云（Axiom Cloud/OpenRouter）运行模型；按加载模型规模自适应调整提示与工具预算。Chat 提供附件、网页搜索、Python 沙箱、Skills 等；Workplace 是多步文件编辑 Agent，每次运行列出改动并支持一键 Undo 与 Rewind。非商业许可（PolyForm Noncommercial），安装包当前未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 GGUF/自建服务器/云三种模型运行方式
- Workplace Agent 逐次列出文件改动并支持一键 Undo 与 Rewind
- 按加载模型规模自适应缩放提示、工具与预算（1B 亦可用）
- 原生 WPF 桌面应用，数据保留在本地 %LOCALAPPDATA%

## 适用场景

- 在本地 PC 上用 GGUF 模型进行私密聊天与文档处理
- 让 Agent 在指定文件夹中执行多步编辑任务并逐条审阅改动
- 通过 /goal 让 Agent 跨多次运行完成较大任务
- 用 @ComputerUse 由视觉模型驱动桌面操作

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A native Windows AI workspace: run models on your own PC, on your own server, or in the cloud.**
> L48: An agent for work that takes more than one step. It plans, uses tools, checks its own result, and
> L51: - **Works in your folder:** it runs commands and edits files in a folder you pick, following its

## 星数曲线

```mermaid
xychart-beta
    title "YoMosa2009/Axiom 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-24 28 → 2026-12-23 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8816fb2a187a` · [字段定义](../../DATASET.md)*
