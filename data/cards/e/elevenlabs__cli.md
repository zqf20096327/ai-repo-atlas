# elevenlabs/cli

⭐ 116 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/elevenlabs/cli) · [官网](https://www.elevenlabs.io) · 组织维护

**面向开发者的 ElevenLabs 平台 CLI：全 API 接入与 Agents as Code 管理**

ElevenLabs 平台的命令行客户端，提供两类能力：将平台全部 API 端点映射为子命令；以及 Agents as Code——以本地 JSON/YAML/TOML 配置文件管理 Conversational AI agent，支持 init 脚手架、push/pull 无损同步、分支与模板、workflow 流程图绘制（本地读取、无需 API key）。认证支持环境变量、.env 文件、单次传参及 CI 场景下的 workload identity federation（OIDC 换取短时 token）。通过 Homebrew/Scoop/npm/安装脚本分发，也可从 Rust 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全部 ElevenLabs API 端点均可作为子命令调用
- Agents as Code：本地配置文件与云端 agent 的无损 push/pull 同步
- workload identity federation：CI/云环境免存储 API key 认证
- agents workflow diagram 将 workflow 配置绘制为 ASCII/mermaid 流程图

## 适用场景

- 在终端直接调用语音合成、图像生成等 ElevenLabs API
- 以配置文件版本化管理对话式 AI agent 并同步到云端
- 在 CI 中免密认证调用 ElevenLabs API
- 审阅 agent workflow 的 diff 时生成流程图

## 场景标签

`语音合成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Command-line interface for the ElevenLabs platform.
> L9: - **Full API access** — every ElevenLabs API endpoint is available as a subcommand (`elevenlabs <resource> <method>`
> L10: - **Agents as Code** — manage Conversational AI agents from local configuration files, with templates, branches, an
> L163: Manage Conversational AI agents from local configuration files. `elevenlabs agents init` scaffolds a project; agen

## 星数曲线

```mermaid
xychart-beta
    title "elevenlabs/cli 星数(近 11 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-06", "2026-12-10", "2026-12-12"]
    y-axis "stars" 103 --> 117
    line [104, 105, 107, 108, 110, 112, 113, 114, 115, 116, 116]
```

2026-11-13 104 → 2026-12-12 116（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3a7866870b1f` · [字段定义](../../DATASET.md)*
