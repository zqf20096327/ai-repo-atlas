# osaurus-ai/osaurus

⭐ 8,271 · Swift · MIT · 推送 2026-12-06 · [GitHub](https://github.com/osaurus-ai/osaurus) · [官网](https://osaurus.ai) · 组织维护

**macOS 本地 AI 代理框架：模型可换而记忆/工具/身份留存**

用 Swift 编写的开源 macOS 代理应用：以一个 Orchestrator 助手分发请求给多个自带工具、记忆与工作文件夹的 agent，支持多步工作流、定时自动化、隔离 Linux VM 沙箱运行代码、浏览器与 macOS 控制、端到端加密的设备同步与 agent 间通信。本地运行时提供 OpenAI/Anthropic/Open Responses/Ollama 兼容 API 端点，也可作为 MCP 服务器与客户端。需 macOS 15.5+ 与 Apple Silicon，沙箱与 Apple Foundation Models 需 macOS 26+。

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

- 本地 API 端点兼容 OpenAI、Anthropic、Open Responses、Ollama 四种格式
- 模型无关：换本地或云端模型后 agent、记忆、工具保持不变
- 内置隐私过滤器，云端发送前在设备上替换姓名、邮箱、密钥等
- 通过 MLX 在 Apple Silicon 上运行本地模型，支持 HF 与 LM Studio 缓存的模型

## 适用场景

- 在 Mac 上离线运行带记忆与工具的个人 AI 助手
- 为现有 OpenAI 兼容客户端提供本地推理端点
- 把 MCP 客户端接入本地 Osaurus 工具
- 定时或通过 webhook 触发多步 agent 工作流

## 场景标签

`AI 助手` `工作流自动化` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L39: Osaurus keeps it on your Mac. Your agents, memory, tools, and keys live locally, work fully offline with local mode
> L111: Osaurus runs a local server with drop-in endpoints for existing tools:
> L113: |API|Endpoint|

## 星数曲线

```mermaid
xychart-beta
    title "osaurus-ai/osaurus 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 8057 --> 8290
    line [8076, 8147, 8157, 8160, 8161, 8162, 8166, 8168, 8173, 8180, 8184, 8188, 8189, 8192, 8205, 8203, 8210, 8213, 8216, 8218, 8223, 8233, 8243, 8244, 8248, 8262, 8271]
```

2026-11-07 8,076 → 2026-12-07 8,271（+195）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6dc4c08edad2` · [字段定义](../../DATASET.md)*
