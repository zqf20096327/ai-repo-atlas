# HyacinthLo/basalt-colab

⭐ 4 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/HyacinthLo/basalt-colab) · 个人维护

**在 Google Colab G4 上运行 DeepSeek/Mistral 大模型的命令行工具与网关**

一个 Python CLI 工具，通过 Google Colab 分配 G4（Blackwell 96 GB）运行时，在其上启动 Basalt 引擎运行 DeepSeek V4.1 Flash 与 Mistral 5 Flash（422B）两个 MoE 模型，本地以 OpenAI/Anthropic 兼容 API（/v1/*）在 :18080 提供服务，并内置 Web 控制台用于模型/量化切换、生命周期管理与用量监控。依赖 Google AI Pro 或 Colab Pro 订阅；权重文件达 228–300 GB，通过 HTTPS 流式加载与 Host RAM KV 降低 SSD 依赖。模型默认应用 abliteration 去审查编辑，可用 --uncensor-scale 0 关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 OpenAI/Anthropic 兼容网关（/v1/chat/completions、/v1/messages 等）
- Web 控制台：模型/量化切换、热重载配置、实时 tok/s 与 CU 花费追踪
- 为 DeepSeek Harness、Claude Code、Codex CLI、OpenCode、Cursor 生成客户端配置
- 内置成本保护：空闲自动停止、会话硬上限、断连即时取消

## 适用场景

- 在 Colab 订阅额度内运行 400B+ MoE 模型而无需自有 GPU
- 将本地编码 Agent（Claude Code/Codex CLI 等）接到 Colab 上运行的模型
- 通过控制台监控显存命中率与 Compute Unit 消耗

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Local OpenAI &amp; Anthropic gateway · Unified Web Control Console · Zero-dependency Python 3.11+ CLI.
> L17: - **One-command coding agent setup:** Native `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/messa
> L100: - **MCP-first allocation & pure-local CLI bridge:** Allocates G4 via Colab Remote MCP (`https://colaboratory.googl

## 星数曲线

```mermaid
xychart-beta
    title "HyacinthLo/basalt-colab 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3faaf80bc4c4` · [字段定义](../../DATASET.md)*
