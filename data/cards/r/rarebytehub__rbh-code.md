# rarebytehub/rbh-code

⭐ 3 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/rarebytehub/rbh-code) · [官网](https://rarebytehub.com) · 组织维护

**面向开发者的终端/浏览器 AI 编码 agent，读写代码并执行命令**

由 Rare Byte Hub 开发的终端与浏览器 AI 编码 agent：读取项目、编辑文件、运行命令与测试、搜索网络，通过 plan/ask/edit/auto 四种权限模式控制自动化程度，默认阻止访问项目外文件。支持多家模型服务商及 OpenAI/Anthropic 兼容 URL，内置文件、搜索、shell、git、测试、网络搜索、图像等工具，支持 MCP 服务器与 skills，可保存并恢复会话。提供 shell 安装脚本、pipx 与源码三种安装方式，需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端 UI 与浏览器版本（rbhcode web）
- 接入 Anthropic、OpenAI、Gemini、DeepSeek、Ollama、LM Studio 等，及任何 OpenAI/Anthropic 兼容 URL
- 四种权限模式（plan 只读到 auto 全自动）
- MCP 服务器与 skills 扩展、会话保存与恢复

## 适用场景

- 在终端用自然语言修复失败的测试并运行验证
- 让 agent 解释一个陌生仓库的结构
- 在浏览器界面进行代码编辑与命令执行
- 以只读 plan 模式让 AI 分析项目而不改动文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An AI coding agent for your terminal and browser, by Rare Byte Hub.
> L5: It reads your project, edits files, runs commands and tests, and searches the web. You stay in control with permissi
> L14: - Works with Anthropic, OpenAI, Gemini, OpenRouter, DeepSeek, xAI, Mistral, Groq, Ollama, LM Studio, and any OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "rarebytehub/rbh-code 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c66842e60827` · [字段定义](../../DATASET.md)*
