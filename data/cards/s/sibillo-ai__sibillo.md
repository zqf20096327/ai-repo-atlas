# sibillo-ai/sibillo

⭐ 12 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/sibillo-ai/sibillo) · [官网](https://sibillo.org/) · 个人维护

**自托管的个人 AI 助手：沙箱执行、本地数据不外泄**

通过 Docker Compose 在自有 Linux 服务器上部署的多用户个人 AI 助手。每次对话运行在独立的 gVisor 沙箱中，助手可搜索网页（经自建 SearXNG）、安装软件、运行代码、生成文档与图表。模型可接本地（Ollama/llama.cpp/vLLM/LM Studio）或远程（OpenAI/Anthropic/DeepSeek/OpenRouter 等）。服务经 MCP 接入 Home Assistant、GitHub、邮件日历等。数据隔离靠 Postgres 行级安全，每晚加密备份，无遥测。要求 Docker 以 root 运行、2GB 起内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每对话独立 gVisor 沙箱，默认无网络，本地网段永不可达
- 本地与远程模型并排接入，逐个显示可用性
- 经 MCP 接入自有服务，每次工具调用前询问用户
- 定时/webhook/事件驱动的后台任务与加密备份

## 适用场景

- 在家庭或小团队服务器上部署私有 AI 助手
- 让助手分析本地文件并生成图表文档
- 通过语音和 MCP 控制家庭服务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **The personal AI assistant you can self-host and trust.**
> L5: It searches the web, writes documents, runs code and works while you sleep:
> L24: - 🧠 **Any model, local or remote.** Your own Ollama, DwarfStar, LM Studio,

## 星数曲线

```mermaid
xychart-beta
    title "sibillo-ai/sibillo 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 3 --> 13
    line [4, 10, 12, 12]
```

2026-12-04 4 → 2027-01-02 12（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `eee0f98121ed` · [字段定义](../../DATASET.md)*
