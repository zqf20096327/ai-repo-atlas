# Spartan-71/AutoCommitt

⭐ 43 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Spartan-71/AutoCommitt) · [官网](https://pypi.org/project/autocommitt/) · 个人维护

**为开发者用本地 Ollama 模型生成 Git 提交信息的 CLI 工具**

AutoCommitt 是一个 FOSS 的命令行工具：读取用户已暂存（git add）的改动，调用本地运行的 Ollama 小型 LLM 生成上下文相关的提交信息，用户可在提交前审阅和编辑，也可用 -p 标志自动推送。默认使用 deepseek-r1:1.5b 模型，支持列出、切换、删除本地模型（切换时自动执行 ollama pull 拉取），并提供查看历史生成记录的 his 命令。全程本地运行，无网络 API 调用。文档声明目前仅限 Windows 平台，macOS 支持列在未来计划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于暂存改动本地生成提交信息，提交前可审阅编辑
- 默认使用 deepseek-r1:1.5b 模型，可切换任意本地 Ollama 模型
- 支持生成后自动推送到远程仓库（-p 标志）
- 提供模型列表/切换/删除与提交历史查看命令

## 适用场景

- 避免每次手写 Git 提交信息
- 代码不能外发、需离线私有环境的提交信息生成
- 多人协作仓库统一快速生成规范的提交描述

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: AutoCommit is a FOSS **AI-powered CLI tool** that generates context-aware commit messages locally.
> L11: - **Local AI-Powered**: Generates commit messages using a small LLM models locally
> L68: By default, **AutoCommitt** uses the `deepseek-r1:1.5b` model to generate commit messages.

## 星数曲线

```mermaid
xychart-beta
    title "Spartan-71/AutoCommitt 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-12"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-12-04 43 → 2026-12-12 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5ced29889697` · [字段定义](../../DATASET.md)*
