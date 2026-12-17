# logicplanes/kaeso

⭐ 93 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/logicplanes/kaeso) · [官网](https://kaeso.app) · 个人维护 · 中文 README

**自托管 AI 网关：为团队统一接入多家模型并管预算**

用 Rust 编写的开源（MIT，无付费版）自托管 AI 网关，在应用与各家模型服务之间提供 OpenAI、Anthropic、Gemini、ElevenLabs 兼容的统一 API，覆盖聊天、嵌入、重排、图像、语音、转录等。内置约 50 个云服务商接入，自有模型服务器（vLLM、Ollama 等）可作为自定义 provider 加入。附带 Web 控制台：SSO/SCIM、按项目的硬预算与限流、密钥池、别名路由与回退、护栏、请求日志、提示词/数据集/评测和 MCP 门户。部署走 Docker Compose、Helm 或云平台模板，依赖 PostgreSQL、ClickHouse、Valkey。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 API 兼容 OpenAI/Anthropic/Gemini/ElevenLabs 格式并做请求-响应转换
- 内置约 50 个云 provider，自有模型服务器可作自定义 provider 接入
- 按组织/项目/成员/密钥的硬预算、限流与密钥池，调用前检查
- 项目级 MCP 门户：一次接入 MCP 服务器供多个 MCP 客户端调用

## 适用场景

- 为团队自建统一的模型访问入口并控制花费
- 在多个模型服务之间配置回退与按权重分流
- 统一管理各家 provider 的 API 密钥与调用日志
- 给编码工具与 MCP 客户端提供单一模型接入点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7:  The open-source AI gateway you run yourself
> L8:  One OpenAI-, Anthropic-, Gemini- and ElevenLabs-compatible API in front of every provider and your own model server
> L79: Built in are Amazon Bedrock, Anthropic, AssemblyAI, Azure, Baidu Qianfan, Baseten, Cartesia, Cerebras, Cloudflare A

## 星数曲线

```mermaid
xychart-beta
    title "logicplanes/kaeso 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 13 --> 100
    line [20, 62, 65, 66, 68, 91, 92, 93]
```

2026-11-25 20 → 2026-12-17 93（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `6272cdc9a1d9` · [字段定义](../../DATASET.md)*
