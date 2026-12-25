# ekondur/AI-Studio

⭐ 52 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ekondur/AI-Studio) · [官网](https://marketplace.visualstudio.com/items?itemName=ekondur.AI-Studio) · 个人维护

**VS 2022 扩展：右键调用 AI 完成代码生成/重构/测试**

面向 Visual Studio 2022/2026 用户的 VSIX 扩展，把 AI 辅助功能直接放进编辑器右键菜单：Code It 生成实现、Add Comments/Summary 生成注释与 XML 文档、Refactor、Explain、Security Check、Add Unit Tests、构建错误解释与修复、Git diff 生成提交信息与 PR 描述等 17 个命令。响应先显示在 Chat 窗口，经 diff 预览后由用户选择 Apply/Cancel，C# 会做语法错误检查。支持 OpenAI、Azure AI、Anthropic、Ollama（本地或云端）四类提供商，可切换任意 OpenAI 兼容端点；会话历史仅存于内存、不写盘。需 VS 17.10+，本地 Ollama 无需 API key。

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

- 右键菜单 17 个命令：重构/注释/单元测试/安全检查/构建错误修复等
- 支持 OpenAI、Azure AI、Anthropic、Ollama（本地/云）并可配置任意 OpenAI 兼容端点
- 响应经 Chat 窗口与 diff 预览确认后才应用，本地 Ollama 无需 API key
- 最多 20 条会话仅存内存，不写盘

## 适用场景

- 写 C#/XAML 代码时右键生成实现、注释与单元测试
- 用 AI 检查代码安全问题和性能瓶颈
- 从 Git diff 一键生成 Conventional Commit 和 PR 描述
- 通过本地 Ollama 在无 API key 环境下使用 AI 辅助编码

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: AI Studio is a Visual Studio 2022, 2026 extension that adds AI-assisted code generation, refactoring, documentation,
> L17: - Supports **OpenAI**, **Azure AI**, **Anthropic (Claude)**, and **Ollama** (local or cloud) — switch provider from

## 星数曲线

```mermaid
xychart-beta
    title "ekondur/AI-Studio 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-11-26 52 → 2026-12-25 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d86c872e61a8` · [字段定义](../../DATASET.md)*
