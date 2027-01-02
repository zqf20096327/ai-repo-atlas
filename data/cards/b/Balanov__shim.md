# Balanov/shim

⭐ 87 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Balanov/shim) · [官网](https://balanov.pro/shim/) · 个人维护

**给终端用户的本地优先 AI harness：统一接入任意模型、MCP 与技能**

Shim 是一个本地优先的 CLI harness：把模型 API、MCP 服务器和 Agent Skills 统一到一条命令行下，支持用自然语言（英语/俄语离线短语或本地路由模型）生成允许清单内的管理命令，变更类操作需确认。单个静态二进制、零依赖、无遥测；原生 OpenAI-compatible 与 Anthropic 适配器，按预设接入 ollama/lmstudio/llamacpp 等托管或本地后端；Shim 本身不是推理引擎，本地权重需经 Ollama 等推理服务器运行。提供 Releases 二进制、go install 与源码构建三种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个静态二进制，零依赖，README 记录 7.29 MiB 与约 10 ms 启动（本机测量）
- 原生 OpenAI-compatible 与 Anthropic 适配器，8+ 预设托管/本地 provider
- SKILL.md 按需懒加载；MCP stdio 与 Streamable HTTP，同一会话无胶水代码
- 默认 ask 权限模式：写文件/shell/MCP 调用需确认，含路径逃逸防护

## 适用场景

- 在终端用自然语言管理本地模型与 MCP 工具
- 零依赖环境下给多 provider 模型接一套统一 CLI
- 把技能文件随代码版本化管理并在会话中按需加载

## 场景标签

`模型网关` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L1: SHIM — any model, any tool, just type. One small adapter between the terminal, models, MCP, Skills and tools.
> L39: - **Bring any model API.** Native OpenAI-compatible and Anthropic adapters, plus presets for popular hosted and loc
> L130: “Any model” means any model exposed through a supported HTTP API. GGUF and other local weights run through Ollama,

## 星数曲线

```mermaid
xychart-beta
    title "Balanov/shim 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 84 --> 88
    line [85, 87, 86, 87, 87]
```

2026-12-04 85 → 2027-01-02 87（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `92530e73d762` · [字段定义](../../DATASET.md)*
