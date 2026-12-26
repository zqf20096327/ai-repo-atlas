# belingud/gptcomet

⭐ 29 · Go · MIT · 推送 2026-11-01 · [GitHub](https://github.com/belingud/gptcomet) · 个人维护 · 中文 README

**为开发者用 LLM 自动生成 Git 提交信息与代码审查的 CLI**

GPTComet 是面向开发者的命令行工具，读取代码变更/diff 后调用大语言模型生成提交信息，并提供 AI 代码审查。关键机制：内置多种 provider 预设与 OpenAI 兼容回退，支持环境变量回退读取 API key、provider 切换与连通性测试、git prepare-commit-msg 钩子集成、敏感数据扫描（off/warn/redact/block）、富提交信息格式与多语言输出。支持 Git 与 SVN 仓库。通过 Homebrew、安装脚本或 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 diff 生成提交信息，支持 git hook 自动填充
- 内置 30+ provider 预设及 OpenAI 兼容自定义回退
- prepare-commit-msg 钩子集成与 provider 连通性测试
- 敏感数据扫描模式（off/warn/redact/block）

## 适用场景

- 每次 git commit 时自动生成规范的提交信息
- 对暂存区的 diff 做 AI 代码审查
- 在多个 LLM provider 之间切换并测试连通性
- 为 SVN 仓库生成提交信息

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L22: GPTComet is an AI-powered developer tool that streamlines your Git workflow and enhances code quality through autom
> L35: - **Support for Multiple Providers**: GPTComet supports multiple providers, including OpenAI, Gemini, Claude/Anthro
> L290: - `gmsg commit`: Generate commit message by changes/diff.

## 星数曲线

```mermaid
xychart-beta
    title "belingud/gptcomet 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-26"]
    y-axis "stars" 28 --> 31
    line [30, 29, 29]
```

2026-11-27 30 → 2026-12-26 29（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bc596b8c5d44` · [字段定义](../../DATASET.md)*
