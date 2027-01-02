# Nayjest/Gito

⭐ 499 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Nayjest/Gito) · [官网](http://gito.bot/) · 个人维护

**给开发者用的 AI 代码审查工具，自动检测 PR 中的问题**

Gito 是一个开源 AI 代码审查命令行工具：对 GitHub pull request 或本地代码变更调用 LLM，检测安全漏洞、缺陷与可维护性问题，并通过 CI/CD 工作流自动审查 PR、以评论形式发布结果、响应维护者评论。支持 OpenAI 兼容 API、Anthropic、Google API、本地推理服务（Ollama/vLLM/llama.cpp 等）以及基于 CLI 的编码代理。定位为无状态客户端工具，代码直接发送到用户配置的推理提供方。已知限制：默认 GITHUB_TOKEN 下无法修改 .github/workflows 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI 兼容 API、Anthropic、Google API 与本地 LLM 服务等多种提供方
- 提供 GitHub Actions / GitLab CI 现成工作流，自动审查 PR 并发布评论
- 无状态客户端设计，代码直接发往用户配置的 LLM 提供方
- 通过 .gito/config.toml 自定义审查提示词、输出模板与后处理

## 适用场景

- 在 GitHub/GitLab 上对 pull request 做自动化 AI 审查
- 本地开发时审查当前分支相对主干的改动
- 在 CI/CD 流水线中设置自动化质量关卡

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: **Gito** is an open-source **AI code reviewer** that works with any language model provider.
> L63: ### 🤖 LLM Providers / Runtimes
> L69: |Local LLM Services `Ollama, vLLM, llama.cpp, SGLang, LM Studio, etc.`|✅ Supported|

## 星数曲线

```mermaid
xychart-beta
    title "Nayjest/Gito 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 482 --> 500
    line [483, 485, 486, 488, 490, 489, 492, 493, 494, 495, 494, 495, 496, 497, 499, 499]
```

2026-12-04 483 → 2027-01-02 499（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a57ca60afba5` · [字段定义](../../DATASET.md)*
