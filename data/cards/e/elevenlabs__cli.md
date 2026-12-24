# elevenlabs/cli

⭐ 117 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/elevenlabs/cli) · [官网](https://www.elevenlabs.io) · 组织维护

**给开发者的 ElevenLabs 平台命令行工具：全 API 接入与 Agent 配置管理**

面向 ElevenLabs 平台的 CLI，提供两类能力：一是把每个平台 API 端点映射为子命令（elevenlabs <resource> <method>），二是 Agents as Code——用本地 JSON/YAML/TOML 配置文件管理对话式 AI agent，支持模板、分支与 push/pull 同步，并在推送前校验远端版本防覆盖。认证走 API key 或 OIDC 工作负载身份联合。由 Rust 编写，通过 Homebrew/Scoop/npm/安装脚本分发，也可从源码 cargo 构建。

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

- 每个 ElevenLabs API 端点对应一个子命令，输出支持 json/table/yaml/csv
- Agents as Code：本地配置文件与平台无损双向同步，push 前校验远端版本
- 支持 OIDC 工作负载身份联合（GitHub Actions/GCP/AWS/Azure/K8s），token 仅驻内存
- say 子命令直接将文本转语音并调用本地播放器播放

## 适用场景

- 在终端或脚本中调用 ElevenLabs 的语音、Flows 图像/视频生成接口
- 用 GitOps 流程管理对话式 AI agent 配置并在 CI 中推送
- 在 CI/云环境中以工作负载身份认证而无需存放 API key
- 命令行里快速把文本转成语音播放，如构建完成提示音

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: Command-line interface for the ElevenLabs platform.
> L10: - **Agents as Code** — manage Conversational AI agents from local configuration files, with templates, branches, an

## 星数曲线

```mermaid
xychart-beta
    title "elevenlabs/cli 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-06", "2026-12-10", "2026-12-22", "2026-12-24"]
    y-axis "stars" 109 --> 118
    line [110, 112, 113, 114, 115, 116, 117, 117]
```

2026-11-25 110 → 2026-12-24 117（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3d1a798728c0` · [字段定义](../../DATASET.md)*
