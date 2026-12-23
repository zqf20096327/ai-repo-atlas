# osaurus-ai/osaurus

⭐ 8,333 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/osaurus-ai/osaurus) · [官网](https://osaurus.ai) · 组织维护

**macOS 本地 AI 代理运行器：内存、技能与工具留在本机**

用 Swift 编写的 macOS 开源代理应用：一个 Orchestrator 助手分派请求给内置代理团队（Planner/Courier/Keeper/Scout/Builder），支持自定义代理、多步工作流、定时自动化、分层记忆与文档库、隔离 Linux VM 沙箱、浏览器/电脑控制、Apple 应用原生工具、端到端加密同步与端到端加密代理间通信。模型可本地（MLX，Apple Silicon）、Apple Foundation Models 或云端互换，切换时代理与记忆保留。提供 OpenAI/Anthropic/Ollama/Open Responses 兼容的本地 API 端点与 MCP 服务端/客户端能力。需要 macOS 15.5+ 与 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地服务器提供 OpenAI/Anthropic/Ollama/Open Responses 格式的 drop-in 端点
- 既是 MCP 服务端也是 MCP 客户端（一键 OAuth 连接远程 MCP）
- 本地模型经 MLX 运行于 Apple Silicon，云端模型切换时代理与记忆保留
- 云发送前的端侧隐私过滤器，替换姓名/邮箱/密钥等敏感内容

## 适用场景

- 在 Mac 上离线运行带持久记忆与工具的个人 AI 助手
- 让现有 OpenAI/Anthropic 兼容客户端接入本地模型端点
- 定时或经 webhook 触发多步自动化工作流
- 向其他 MCP 客户端暴露本机代理工具

## 场景标签

`工作流自动化` `AI 助手` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L6:  Agents, memory, tools, and identity that live on your Mac. Built purely in Swift. Fully offline. Open source.
> L43: You talk to one assistant, the **Orchestrator**. Ask in your own words and it decides how to handle the request:
> L78: - **Local**: Gemma, Qwen, GPT-OSS, Llama, LFM, and more, running on Apple Silicon through MLX. Osaurus publishes cu

## 星数曲线

```mermaid
xychart-beta
    title "osaurus-ai/osaurus 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 8190 --> 8346
    line [8205, 8203, 8210, 8213, 8216, 8218, 8223, 8233, 8243, 8244, 8248, 8262, 8271, 8276, 8284, 8290, 8292, 8299, 8304, 8305, 8307, 8311, 8314, 8322, 8324, 8331, 8333]
```

2026-11-24 8,205 → 2026-12-23 8,333（+128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8310c15406ce` · [字段定义](../../DATASET.md)*
