# ghbalf/freecad-ai

⭐ 689 · Python · LGPL-2.1 · 推送 2026-12-27 · [GitHub](https://github.com/ghbalf/freecad-ai) · 个人维护

**FreeCAD 的 AI 助手工作台：自然语言生成 3D 模型**

以 FreeCAD 工作台（Workbench）形式安装的插件，将自然语言描述转换为可执行的 FreeCAD Python 代码以生成 3D 模型。提供聊天 dock 面板、Plan/Act 两种执行模式（先审阅代码或自动执行）、50 个结构化 FreeCAD 工具调用、MCP 服务器接入、技能（Skills）系统与错误自动重试。支持 29 个 LLM 提供商及任意 OpenAI 兼容端点，本地 Ollama 无需 API key。README 声明项目处于 Alpha 阶段，LLM 生成的代码可能导致 FreeCAD 崩溃；主要在 Linux 上开发测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-2.1 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 安装:github 包 `release-assets` 月下载无数据

## 能力要点

- 自然语言生成并执行 FreeCAD Python 代码建模
- 50 个结构化工具调用与 Plan/Act 执行模式
- 29 个 LLM 提供商支持，含本地 Ollama
- 零外部 Python 依赖，仅用 stdlib

## 适用场景

- 在 FreeCAD 中用对话方式生成 3D 零件模型
- 本地 Ollama 环境下离线驱动 CAD 建模助手
- 通过自定义 Python 工具和技能扩展建模流程

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: An AI-powered assistant workbench for FreeCAD that generates and executes Python code to create 3D models from natur
> L24: - **29 LLM providers** — Anthropic, OpenAI, Ollama, Gemini, OpenRouter, Requesty, Opper, Cloudflare Workers AI, Moo
> L34: - FreeCAD 1.0+ (integration tests pass on 1.0.1, 1.0.2, 1.1.1, 1.1.4 and the 26.3 release candidate; day-to-day GUI

## 星数曲线

```mermaid
xychart-beta
    title "ghbalf/freecad-ai 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 645 --> 690
    line [648, 650, 651, 652, 654, 656, 657, 658, 660, 662, 663, 665, 668, 670, 672, 673, 676, 679, 684, 685, 687, 687]
```

2026-12-04 648 → 2027-01-02 687（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d304ec559867` · [字段定义](../../DATASET.md)*
