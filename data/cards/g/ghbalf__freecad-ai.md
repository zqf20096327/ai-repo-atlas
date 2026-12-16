# ghbalf/freecad-ai

⭐ 658 · Python · LGPL-2.1 · 推送 2026-12-14 · [GitHub](https://github.com/ghbalf/freecad-ai) · 个人维护

**FreeCAD 的 AI 助手工作台插件：自然语言生成 3D 模型**

以 FreeCAD 工作台形式安装的 AI 助手插件，接收自然语言描述后生成并执行 Python 代码来创建 3D 模型。提供聊天面板、Plan/Act 两种执行模式（审阅或自动执行代码）、50 个结构化 FreeCAD 操作的工具调用、错误自纠正重试（最多 3 次）、会话保存/恢复、上下文压缩与图像附件。零外部依赖，仅用 Python 标准库；需 FreeCAD 1.0+ 和一个 LLM 提供方（本地 Ollama 或云端 API key）。主要在 Linux 上开发测试，macOS/Windows 路径未经维护者验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | LGPL-2.1 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 安装:github 包 `release-assets` 月下载无数据

## 能力要点

- 支持 27 个 LLM 提供方及任意 OpenAI 兼容端点
- 50 个结构化 FreeCAD 操作的工具调用与工具重排序
- 错误自纠正：失败代码回传 LLM 自动重试
- 技能系统与 /optimize-skill 迭代优化指令

## 适用场景

- 用自然语言描述生成 FreeCAD 3D 模型
- 本地 Ollama 模型离线驱动 CAD 建模
- 让 AI 在 Act 模式下自动执行建模操作
- 通过技能封装齿轮、外壳等常用建模流程

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: An AI-powered assistant workbench for FreeCAD that generates and executes Python code to create 3D models from natur
> L24: - **27 LLM providers** — Anthropic, OpenAI, Ollama, Gemini, OpenRouter, Requesty, Opper, Cloudflare Workers AI, Moo
> L34: - FreeCAD 1.0+ (integration tests pass on 1.0.1, 1.0.2, 1.1.1, 1.1.4 and the 26.3 release candidate; day-to-day GUI

## 星数曲线

```mermaid
xychart-beta
    title "ghbalf/freecad-ai 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 625 --> 661
    line [628, 630, 633, 634, 635, 638, 639, 642, 643, 642, 643, 646, 648, 650, 651, 652, 654, 656, 657, 658]
```

2026-11-17 628 → 2026-12-16 658（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `1fa80d26bee2` · [字段定义](../../DATASET.md)*
