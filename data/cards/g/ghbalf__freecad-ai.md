# ghbalf/freecad-ai

⭐ 672 · Python · LGPL-2.1 · 推送 2026-12-23 · [GitHub](https://github.com/ghbalf/freecad-ai) · 个人维护

**FreeCAD 的 AI 助手工作台：自然语言生成 3D 模型**

以 FreeCAD Workbench 形式安装的 AI 助手插件，把自然语言描述转成 Python 代码并在 FreeCAD 中执行以生成 3D 模型。提供聊天界面、Plan/Act 两级执行模式、50 个结构化 FreeCAD 工具调用、技能系统与技能优化器、错误自动重试（最多 3 次）、上下文压缩与会话恢复。无外部 Python 依赖，仅用标准库；接入 28 个 LLM 提供商及任意 OpenAI 兼容端点，支持本地 Ollama。声明为 Alpha 阶段软件，LLM 生成的代码可能导致 FreeCAD 崩溃。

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

- 50 个结构化 FreeCAD 工具调用与 Plan/Act 执行模式
- 28 个 LLM 提供商接入，支持本地 Ollama 与 OpenAI 兼容端点
- 技能系统与 /optimize-skill 迭代优化器
- 错误自纠正：失败代码回传 LLM 自动重试

## 适用场景

- 用自然语言在 FreeCAD 中生成 3D 模型
- 本地离线环境下通过 Ollama 驱动 CAD 建模助手
- 为常用建模流程编写可复用的技能指令集

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: An AI-powered assistant workbench for FreeCAD that generates and executes Python code to create 3D models from natur
> L24: - **28 LLM providers** — Anthropic, OpenAI, Ollama, Gemini, OpenRouter, Requesty, Opper, Cloudflare Workers AI, Moo

## 星数曲线

```mermaid
xychart-beta
    title "ghbalf/freecad-ai 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 636 --> 673
    line [639, 642, 643, 642, 643, 646, 648, 650, 651, 652, 654, 656, 657, 658, 660, 662, 663, 665, 668, 670, 670]
```

2026-11-25 639 → 2026-12-24 670（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0d761968fa62` · [字段定义](../../DATASET.md)*
