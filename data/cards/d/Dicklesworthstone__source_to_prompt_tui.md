# Dicklesworthstone/source_to_prompt_tui

⭐ 24 · TypeScript · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/Dicklesworthstone/source_to_prompt_tui) · 个人维护

**终端 TUI：把源码文件组合成 LLM 可用的结构化提示词**

面向 AI 辅助开发流程的终端工具：以树形浏览器选择项目文件，实时显示语法高亮预览与行数/大小，用 tiktoken（cl100k_base）估算 token 数、上下文占用与 API 成本，最后生成带 XML 风格标签（preamble/goal/files）的结构化提示词，可复制或保存。支持预设保存、.gitignore 递归过滤、二进制文件自动过滤，以及经 Terser/csso 等压缩代码与去除注释以降低 token 量。安装器提供 macOS/Linux/Windows 预编译二进制，其他平台可从源码构建（需 git + Bun）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- vim 风格键位的树形文件浏览器，支持按文件类型一键选择
- tiktoken 实时 token 估算与 128K 上下文用量条、成本估算
- XML 风格结构化输出与带统计信息的 ASCII 项目树
- 代码压缩与注释剥离（Terser/csso/html-minifier-terser）

## 适用场景

- 把项目代码上下文发给 ChatGPT/Claude 等模型前组装提示词
- 在多轮开发会话间用预设复用同一组文件选择
- 压缩大文件代码以控制 token 消耗

## 场景标签

 · 领域:开发者工具/LLM 工作流

## 证据(README 行号)

> L8: A world-class terminal UI for combining source code files into LLM-ready prompts. Features a tree explorer with file
> L32: Modern AI-assisted development often requires sharing code context with large language models. But getting that con

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/source_to_prompt_tui 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-19", "2026-12-24"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-25 23 → 2026-12-24 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `08f73025ba62` · [字段定义](../../DATASET.md)*
