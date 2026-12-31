# schornai/schornai

⭐ 13 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/schornai/schornai) · [官网](https://schorn.ai) · 组织维护

**团队自托管 AI 工作区：构建 agent、文档搜索与音频转录**

schorn.ai 将 AI agent、文档搜索和音视频转录整合到一个自托管工作区中，通过共享 Web 界面供团队使用。关键机制：本地推理（Ollama 或 Apple Silicon 上的 MLX Whisper）可将模型处理保留在自有基础设施内，也可配置外部模型服务商；agent 支持配置角色、指令、模型、文档访问权限及工具执行前的审批；集成 MCP 工具与按用户 OAuth；支持用户/权限/SSO 管理与跨设备同步。限制：机器服务仅支持 macOS Apple Silicon 与 Linux，完整部署需 Docker、Supabase、证书等独立配置步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可配置角色、指令、模型、文档访问与工具审批的 agent 构建
- Ollama 本地推理与 OpenAI/Anthropic/Google/Mistral 等外部服务商接入
- MLX Whisper 在 Apple Silicon 上本地转录音视频为可编辑文本
- MCP 集成与平台 MCP 暴露，支持四级访问控制

## 适用场景

- 为团队搭建自托管的 AI agent 工作区
- 在共享知识库中组织可搜索文档并进行检索问答
- 将会议录音转录为可编辑文本并保持数据在本地
- 通过 MCP 与 OAuth 给 agent 接入受控的外部工具

## 场景标签

`RAG` `语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: schorn.ai brings AI agents, document search, and audio transcription into one
> L24: - **Choose your models.** Use Ollama locally or configure external providers such

## 星数曲线

```mermaid
xychart-beta
    title "schornai/schornai 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-16", "2026-12-31"]
    y-axis "stars" 9 --> 14
    line [10, 12, 13, 13]
```

2026-12-02 10 → 2026-12-31 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `21b35bce9f75` · [字段定义](../../DATASET.md)*
