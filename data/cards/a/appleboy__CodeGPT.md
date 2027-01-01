# appleboy/CodeGPT

⭐ 1,504 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/appleboy/CodeGPT) · 个人维护 · 中文 README

**用 LLM 生成 git commit 信息与代码评审摘要的 Go CLI**

以 Go 编写的命令行工具：读取 git diff，调用 LLM 生成符合 conventional commits 规范的提交信息，或生成简要代码评审；安装时自动配置 git prepare-commit-msg hook。支持自定义 diff 上下文行数、文件排除模式、提交信息翻译（en/zh-tw/zh-cn/ja）、SOCKS/HTTP 代理、流式输出与自定义 prompt 模板。凭据可存入 OS keyring，或通过 shell 命令从密码管理器/密钥服务动态获取并按间隔刷新。提供 brew、choco、安装脚本、二进制、go install 及 devcontainer 多种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动安装 git prepare-commit-msg hook，生成符合 conventional commits 的提交信息
- 多提供商接入：Azure OpenAI、OpenAI、Gemini/VertexAI、Anthropic、Ollama、Groq、OpenRouter、LiteLLM、OpenLLM
- API key helper：从 1Password/AWS Secrets Manager 等动态取密并缓存刷新
- prompt 模板可自定义，支持流式输出与多语言提交信息

## 适用场景

- 提交代码时自动生成规范化的 commit message
- 在命令行快速获取一次 diff 的代码评审摘要
- 通过 LiteLLM/Ollama 等接入自有或本地模型后端
- 团队统一提交信息语言（如 zh-cn）与 prompt 模板

## 场景标签

`代码审查` `AI 写作` · 领域:编码与开发

## 证据(README 行号)

> L7: A CLI tool written in Go that generates git commit messages or provides code review summaries using ChatGPT AI (gpt-
> L20: - Supports Azure OpenAI Service, OpenAI API, [Gemini][60], [Anthropic][100], [Ollama][41], [Groq][30], [OpenRouter]
> L27: - Generates brief code reviews.

## 星数曲线

```mermaid
xychart-beta
    title "appleboy/CodeGPT 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-10", "2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1501 --> 1505
    line [1502, 1503, 1504, 1503, 1504, 1504]
```

2026-12-02 1,502 → 2027-01-01 1,504（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `41781bc14160` · [字段定义](../../DATASET.md)*
