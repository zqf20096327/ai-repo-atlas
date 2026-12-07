# di-sukharev/opencommit

⭐ 7,553 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/di-sukharev/opencommit) · [官网](https://www.npmjs.com/package/opencommit) · 个人维护

**为开发者用 LLM 自动生成 git 提交信息的 CLI 工具**

以 `oco` 命令运行的 git 提交信息生成 CLI：对暂存更改调用 LLM 生成符合 Conventional Commit 的提交信息，支持 GitMoji、多语言输出、提交描述后缀、@commitlint 提示模块切换等配置项。默认使用 OpenAI，可切换至 Anthropic、Azure、Gemini、Groq、DeepSeek、OpenRouter 等十余个云端提供方，也支持通过 Ollama 或 llama.cpp 使用本地模型，并可配置任意 OpenAI 兼容网关地址。通过 npm 全局安装，API key 存于本地配置文件。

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

- 对暂存更改一键生成提交信息，支持 GitMoji 与多语言输出
- 支持十余个 LLM 提供方及 OpenAI 兼容网关自定义 URL
- 可接入本地 Ollama 或 llama.cpp 服务，支持远程端点
- 提供 @commitlint 提示模块与 7 天缓存的多提供方模型列表管理

## 适用场景

- 为日常暂存的代码更改快速生成规范的提交信息
- 在没有外网的开发机上用 Ollama 本地模型生成提交信息
- 让团队提交信息遵循项目自己的 @commitlint 规则

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  Auto-generate meaningful commits in a second
> L36: You can call OpenCommit with `oco` command to generate a commit message for your staged changes:
> L45: ### Running locally with Ollama

## 星数曲线

```mermaid
xychart-beta
    title "di-sukharev/opencommit 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 7541 --> 7558
    line [7542, 7543, 7545, 7546, 7548, 7549, 7552, 7554, 7553, 7552, 7554, 7555, 7554, 7555, 7557, 7555, 7554, 7553, 7553]
```

2026-11-07 7,542 → 2026-12-07 7,553（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `05ac1e41ac72` · [字段定义](../../DATASET.md)*
