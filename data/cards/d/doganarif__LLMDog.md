# doganarif/LLMDog

⭐ 80 · Go · MIT · 推送 2026-12-13 · [GitHub](https://github.com/doganarif/LLMDog) · [官网](https://llmdog.arif.sh) · 个人维护

**开发者向 LLM 分享代码上下文的 CLI：选文件并生成 Markdown**

命令行工具，通过交互式 TUI 选择项目中的文件与目录，自动遵循 .gitignore 排除无关文件，生成带目录树和语法高亮 Markdown 格式的报告并复制到剪贴板，供粘贴到 LLM 聊天界面。面向需要与 Claude、ChatGPT 等模型讨论代码的开发者，覆盖代码评审、调试、重构建议、文档生成等场景。Go 编写，支持 macOS/Linux/Windows，提供源码构建与 Homebrew 两种安装方式，无需配置即可使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交互式 TUI 浏览与递归选择文件/目录
- 自动遵循 .gitignore 排除构建产物等无关文件
- 生成带目录树与文件内容的 Markdown 并复制到剪贴板
- Go 构建，跨平台（macOS/Linux/Windows）

## 适用场景

- 只分享相关文件让 LLM 帮忙修 bug
- 请 LLM 对特定组件做代码评审
- 为项目或模块生成文档

## 场景标签

 · 领域:开发者工具/LLM 辅助

## 证据(README 行号)

> L6: **LLMDog** is a developer-friendly command-line tool that simplifies sharing your code with Large Language Models (L
> L36: - **Cross-Platform:** Built with Go, LLMDog works on macOS, Linux, and Windows.

## 星数曲线

```mermaid
xychart-beta
    title "doganarif/LLMDog 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 79 --> 81
    line [80, 80]
```

2026-11-22 80 → 2026-12-21 80（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ae37cd800651` · [字段定义](../../DATASET.md)*
