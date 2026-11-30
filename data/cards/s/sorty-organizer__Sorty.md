# sorty-organizer/Sorty

⭐ 62 · Swift · GPL-3.0 · 推送 2026-11-24 · [GitHub](https://github.com/sorty-organizer/Sorty) · [官网](https://sorty-organizer.github.io/Sorty/) · 个人维护

**macOS 原生 AI 文件夹整理应用，按语义归类文件**

SwiftUI 编写的 macOS 应用，读取文件内容与元数据并交给用户配置的 AI 提供方分析，生成语义命名的文件夹整理方案；移动文件前可交互预览与调整，支持历史记录与回滚、重复文件审查、dry-run 与排除规则。内置从既有目录结构与人工修正中学习的 Learnings 档案（AES-256 本地加密存储），提供 Finder 右键扩展、sorty:// deeplink 与菜单栏入口。应用未签名，安装后需移除隔离属性；Auto-Organize 需先配置有效提供方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于文件内容与上下文的语义化文件夹归类，移动前交互式预览
- 多 AI 提供方：OpenAI、Anthropic、Gemini、Groq、OpenRouter、Ollama、Apple 端侧模型及自定义 OpenAI 兼容端点
- Learnings 档案从目录结构、人工修正与取消操作中持续学习
- Agent 技能导出：Codex/Claude Code/OpenCode 等可在无 app 情况下执行整理、重命名、查重与恢复

## 适用场景

- 整理开发者/摄影师等不同工作流的本地文件目录
- 自动监视指定文件夹并后台整理新文件
- 离线整理：用 Ollama 或 Apple 端侧模型处理隐私敏感目录
- 让命令行 agent 执行文件整理与重复文件清理

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: A native macOS SwiftUI app that uses AI to organize files into relevant, semantically named folders.
> L22:  - OpenAI, OpenCode Zen and Go, Anthropic, Gemini, Groq, OpenRouter, Ollama, and custom OpenAI-compatible endpoints

## 星数曲线

```mermaid
xychart-beta
    title "sorty-organizer/Sorty 星数(近 14 点)"
    x-axis ["2026-10-28", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-30"]
    y-axis "stars" 50 --> 63
    line [52, 53, 54, 51, 55, 56, 57, 56, 58, 59, 60, 61, 62, 62]
```

2026-10-28 52 → 2026-11-30 62（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `233ff14deb8e` · [字段定义](../../DATASET.md)*
