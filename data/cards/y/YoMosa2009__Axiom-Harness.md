# YoMosa2009/Axiom-Harness

⭐ 28 · C# · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/YoMosa2009/Axiom-Harness) · [官网](https://yomosa2009.github.io/Axiom-Harness/) · 个人维护

**Windows 原生 AI 工作台：本地/服务器/云端跑模型并带文件编辑 Agent**

用 C# 与 WPF（.NET 10，无 Electron）构建的 Windows 桌面应用，支持三种模型运行方式：本地 GGUF（llama.cpp）、自建 OpenAI 兼容端点、Axiom Cloud 订阅（$9/月）或 OpenRouter key。Chat 提供附件、网页搜索、Python 沙箱、Skills/Plugins；Workplace 是多步 Agent，在指定文件夹内执行命令与编辑文件，逐项变更可一键 Undo，Rewind 可回退到任意消息前，支持 /goal 多轮任务、后台浏览器与 @ComputerUse 桌面操控。应用按加载的模型规模自适应调整提示与工具预算。安装包未代码签名，需手动放行 Windows 警告；许可为 PolyForm Noncommercial（非商业）。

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

- 本地 GGUF（llama.cpp）/自建 OpenAI 端点/云三种运行方式
- Workplace Agent：文件编辑、逐项 Undo、Rewind 回退、构建检查
- 按模型规模自适应缩放提示与工具预算（1B 模型仍可用）
- @ComputerUse 用视觉模型驱动桌面并校验每步操作

## 适用场景

- 在个人电脑上离线运行 GGUF 模型进行日常对话
- 让 Agent 在指定文件夹内改代码并逐步审查/撤销变更
- 用 /goal 下达跨多次运行的较大任务
- 接入自有服务器或 OpenRouter key 使用自己的模型

## 场景标签

`AI 助手` `聊天机器人` `编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A native Windows AI workspace: run models on your own PC, on your own server, or in the cloud.**
> L48: An agent for work that takes more than one step. It plans, uses tools, checks its own result, and
> L20: - **Native, not a web wrapper.** C# and WPF on .NET 10, with no Electron.

## 星数曲线

```mermaid
xychart-beta
    title "YoMosa2009/Axiom-Harness 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-25 28 → 2026-12-26 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `000abb073c34` · [字段定义](../../DATASET.md)*
