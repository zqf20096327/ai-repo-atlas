# elevenlabs/cli

⭐ 116 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/elevenlabs/cli) · [官网](https://www.elevenlabs.io) · 组织维护

**面向 ElevenLabs 平台用户的命令行客户端与语音 Agent 配置管理工具**

为 ElevenLabs 平台提供的 Rust 编写 CLI：一方面把平台全部 API 端点映射为子命令，用户可从终端调用语音合成、Flows 图像/视频生成等接口；另一方面提供 Agents as Code 工作流，用本地 JSON/YAML/TOML 配置文件管理对话式 AI Agent，支持 init/push/pull 同步、分支、模板与工作流流程图绘制。认证支持 API key 环境变量、.env 文件及 CI 场景下的 workload identity federation（OIDC 换取短期令牌）。安装覆盖 Homebrew/Scoop/npm/脚本/源码构建。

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

- 全部 API 端点暴露为 `elevenlabs <resource> <method>` 子命令
- Agents as Code：本地 JSON/YAML/TOML 配置与平台无损往返同步
- workload identity federation 支持 GitHub Actions/GCP/AWS/Azure/K8s OIDC 令牌认证
- `agents workflow diagram` 本地离线渲染工作流 ASCII/mermaid 流程图

## 适用场景

- 在终端直接调用文本转语音并播放（elevenlabs say）
- 以配置文件方式版本化管理对话式 AI Agent 并推拉同步
- 在 CI 中无静态密钥认证并调用 ElevenLabs API
- 用流程图审阅 Agent 工作流的结构与分支

## 场景标签

`语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Command-line interface for the ElevenLabs platform.
> L9: - **Full API access** — every ElevenLabs API endpoint is available as a subcommand (`elevenlabs <resource> <method>`
> L10: - **Agents as Code** — manage Conversational AI agents from local configuration files, with templates, branches, an

## 星数曲线

```mermaid
xychart-beta
    title "elevenlabs/cli 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-06", "2026-12-10", "2026-12-17"]
    y-axis "stars" 106 --> 117
    line [107, 108, 110, 112, 113, 114, 115, 116, 116]
```

2026-11-18 107 → 2026-12-17 116（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `045a04c7409f` · [字段定义](../../DATASET.md)*
