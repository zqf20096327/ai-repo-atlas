# ekondur/AI-Studio

⭐ 52 · C# · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ekondur/AI-Studio) · [官网](https://marketplace.visualstudio.com/items?itemName=ekondur.AI-Studio) · 个人维护

**Visual Studio 扩展：右键调用 AI 完成重构/测试/审查**

面向 Visual Studio 2022/2026 的 VSIX 扩展，在编辑器右键菜单中集成 AI 辅助编码命令，覆盖代码生成、重构、注释与 XML 文档、单元测试生成、安全检查、性能分析、构建错误解释与修复，以及基于 Git diff 的提交信息/PR 描述生成。用户在 Options 页配置 OpenAI、Azure AI、Anthropic 或 Ollama 四类提供商之一（本地 Ollama 无需 API key），也支持任意 OpenAI 兼容端点。所有响应先在 Chat 窗口展示，经 diff 预览确认后才会改写文件；本地构建需 .NET Framework 4.8 SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 右键菜单内置 15+ 命令：Code It、Refactor、Add Unit Tests、Security Check、Fix Build Error 等
- 支持 OpenAI、Azure AI、Anthropic、Ollama（本地/云）四种提供商及任意 OpenAI 兼容端点
- 响应先经 Chat 窗口与 diff 预览确认后才应用，支持 C# 语法错误检查
- Git 命令读取暂存/分支 diff 生成提交信息与 PR 描述，diff 超 48,000 字符时拒绝

## 适用场景

- 在 Visual Studio 中选中方法后右键生成单元测试或 XML 文档
- 对涉及 I/O、加密的代码做安全检查并获取修复建议
- 右键 Error List 中的诊断项，让 AI 解释或修复构建错误
- 从 Git diff 起草 Conventional Commit 与 PR 描述

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: AI Studio is a Visual Studio 2022, 2026 extension that adds AI-assisted code generation, refactoring, documentation,
> L15: - Supports **OpenAI**, **Azure AI**, **Anthropic (Claude)**, and **Ollama** (local or cloud) — switch provider from
> L23: - An API key for your chosen provider (not required for local Ollama) with network access from the IDE.

## 星数曲线

```mermaid
xychart-beta
    title "ekondur/AI-Studio 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-11-21 52 → 2026-12-20 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ee34e0cfd7cd` · [字段定义](../../DATASET.md)*
