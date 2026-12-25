# newdee/git-commit-helper

⭐ 18 · Rust · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/newdee/git-commit-helper) · [官网](https://crates.io/crates/git-commit-helper) · 个人维护

**CLI 工具：用 LLM 为 Git 暂存区自动生成提交信息**

命令行工具，读取 Git 暂存区的 diff 并调用大语言模型生成提交信息，支持在 lazygit 中配合使用。支持 OpenAI、Anthropic、Ollama 三种模型提供方，通过环境变量配置 API key 与端址，未指定 --model 时按提供方选择默认模型。大 diff 按文件边界切分为多块，并发分别摘要后再生成提交信息，块大小可通过 --chunk-size 调整。安装方式为下载 release 包或 cargo install。许可证为 MITNC-1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI/Anthropic/Ollama 三种提供方，逐次配置一个
- 大 diff 按 --chunk-size 切块并发摘要后生成提交信息
- 可在 lazygit 内直接调用生成提交
- cargo install 一条命令安装，或使用 release 包

## 适用场景

- 写不出合适的 commit message 时自动生成
- 在 lazygit 工作流中快速提交
- 处理超出单次上下文的大体积暂存 diff

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L4: Git Commit Helper is a practical tool that leverages large language models (LLMs) to analyze changes in a Git reposi
> L20: This tool supports **OpenAI, Anthropic, or Ollama** as the language model provider.

## 星数曲线

```mermaid
xychart-beta
    title "newdee/git-commit-helper 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-25"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-26 17 → 2026-12-25 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fad6516d5a0e` · [字段定义](../../DATASET.md)*
