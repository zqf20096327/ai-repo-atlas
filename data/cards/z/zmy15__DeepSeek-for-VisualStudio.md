# zmy15/DeepSeek-for-VisualStudio

⭐ 165 · C# · MIT · 推送 2026-12-28 · [GitHub](https://github.com/zmy15/DeepSeek-for-VisualStudio) · [官网](https://marketplace.visualstudio.com/items?itemName=zmy15.DS4-VS) · 个人维护 · 中文 README

**面向 Visual Studio 用户的 DeepSeek 编码助手扩展**

一个 VSIX 扩展，将编码助手集成到 Visual Studio 2022（17.14+）与 Visual Studio 2026 IDE 中：流式对话、内联代码补全（FIM ghost text、Ctrl+I 内联编辑）、以及五个专职 agent（Ask/Explore/Plan/Edit/Build）通过 handoff 协作，配备 30 个内置工具与 MCP 工具、只读/写入边界在运行时强制执行、修改以逐 hunk diff 审核呈现。默认使用 DeepSeek API key，也可配置任意 OpenAI 兼容端点（含 Anthropic Messages 与 OpenAI Responses 三种协议）。仅支持 Windows x64，不提供 VS Code 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个专职 agent 协作，30 个内置工具加 MCP 工具，只读边界运行时强制
- 内联补全（FIM）与 Ctrl+I 自然语言内联编辑，AI 修改以逐 hunk diff 审核并自动备份
- 支持三种自定义端点协议（OpenAI Chat / Anthropic Messages / OpenAI Responses）
- 双语界面（2100+ 本地化字符串）、PaddleOCR 或 Windows 内置 OCR 的本地 OCR

## 适用场景

- 在 Visual Studio 内对话式解释代码、排查错误
- 让 agent 制定多文件修改计划并逐步执行、构建验证
- 接入自定义 OpenAI 兼容端点作为 IDE 编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: **DeepSeek Chat for Visual Studio** is a VSIX extension that brings a full agentic coding assistant into the
> L103: **Agentic** — five specialised agents (Ask / Explore / Plan / Edit / Build) that hand work off to each other;
> L134: The default provider requires a DeepSeek API key (platform.deepseek.com);

## 星数曲线

```mermaid
xychart-beta
    title "zmy15/DeepSeek-for-VisualStudio 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 152 --> 166
    line [153, 154, 155, 156, 157, 159, 160, 162, 161, 162, 164, 165, 165]
```

2026-12-03 153 → 2027-01-01 165（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `4b7381a6fb24` · [字段定义](../../DATASET.md)*
