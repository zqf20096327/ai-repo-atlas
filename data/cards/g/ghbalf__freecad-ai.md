# ghbalf/freecad-ai

⭐ 670 · Python · LGPL-2.1 · 推送 2026-12-22 · [GitHub](https://github.com/ghbalf/freecad-ai) · 个人维护

**FreeCAD 的 AI 助手工作台：从自然语言生成 3D 模型**

以 FreeCAD 工作台（Mod）形式安装的插件，通过聊天界面接收自然语言描述，生成并执行 Python 代码创建 3D 模型。提供 Plan/Act 两种模式（先审阅代码或自动执行）、50 个结构化 FreeCAD 工具调用、错误自纠正重试、技能（Skills）系统与技能优化器、MCP 服务器接入、会话保存恢复。仅依赖 Python 标准库，零外部依赖；要求 FreeCAD 1.0+ 及一个 LLM 提供商（本地 Ollama 或云端 API key）。主要在 Linux 上开发测试，macOS/Windows 未经维护者验证。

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
- 50 个结构化工具调用 + Plan/Act 双模式执行
- 27 个 LLM 提供商接入，含本地 Ollama 与任意 OpenAI 兼容端点
- MCP 服务器接入与视觉路由回退机制

## 适用场景

- 在 FreeCAD 中用对话方式生成 3D 零件模型
- 让 AI 自动执行参数化建模操作（齿轮、紧固件孔等）
- 本地 Ollama 离线环境下做 CAD 辅助设计

## 场景标签

`AI 助手` `代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: An AI-powered assistant workbench for FreeCAD that generates and executes Python code to create 3D models from natur
> L24: - **27 LLM providers** — Anthropic, OpenAI, Ollama, Gemini, OpenRouter, Requesty, Opper, Cloudflare Workers AI, Moo
> L30: - **Zero external dependencies** — uses only Python stdlib (`urllib`, `json`, `threading`, `ssl`)

## 星数曲线

```mermaid
xychart-beta
    title "ghbalf/freecad-ai 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 635 --> 673
    line [638, 639, 642, 643, 642, 643, 646, 648, 650, 651, 652, 654, 656, 657, 658, 660, 662, 663, 665, 668, 670]
```

2026-11-24 638 → 2026-12-23 670（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d06d715e96f1` · [字段定义](../../DATASET.md)*
