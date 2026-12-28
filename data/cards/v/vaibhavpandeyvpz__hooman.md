# vaibhavpandeyvpz/hooman

⭐ 17 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/vaibhavpandeyvpz/hooman) · [官网](https://vaibhavpandey.com/hooman/) · 个人维护

**给团队的本地优先开源 AI agent 运行时（CLI/VS Code）**

面向需要完整工具链的团队：读取代码库、编辑文件、运行命令、自动化频道、产出设计稿，覆盖终端、VS Code 与 ACP 客户端多种使用面。首次启动可选 llama.cpp（GGUF）或 MLX 本地推理，权重按需下载，也可配置 OpenAI 兼容端点或托管提供商；MIT 许可、无账号、无遥测，配置与会话存于 ~/.hooman，密钥存于 OS 凭据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、VS Code、ACP、daemon 频道与 Design mode 共享同一运行时
- 本地优先：llama.cpp（GGUF）与 Apple Silicon MLX，无需 API key 即可启动
- MCP + OAuth 工具接入、子代理、审批与后台 shell 任务
- Voice chat：audio.cpp 转录与 Pocket TTS 语音回复

## 适用场景

- 在终端或 VS Code 中让 agent 读取代码库并执行修改
- 通过 daemon 用 Slack/Telegram/cron 驱动自动化任务
- 离线或私有化环境下运行 agent（本地权重 + 自有密钥）

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L24: Hooman is a mature, local-first AI agent runtime for teams that want the full stack — not a thin chat wrapper. It r
> L57: - **Local-first by default** — first-run setup offers llama.cpp (GGUF) and Apple Silicon MLX; weights download on d
> L63: - Models — run locally, connect to a hosted provider like Google, or use an OpenAI-compatible endpoint.

## 星数曲线

```mermaid
xychart-beta
    title "vaibhavpandeyvpz/hooman 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-26", "2026-12-28"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-29 16 → 2026-12-28 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9a6207d81e16` · [字段定义](../../DATASET.md)*
