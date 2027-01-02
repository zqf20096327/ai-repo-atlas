# lijunzh/koda

⭐ 18 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lijunzh/koda) · [官网](https://lijunzh.github.io/koda/) · 个人维护

**沙盒默认开启的开源 AI 编码 agent，支持多模型与本地模型**

Rust 编写的 CLI 编码 agent，读取并编辑项目文件、运行命令，命令默认在操作系统级沙盒内执行；沙盒外操作经第二模型或用户批准。支持 Claude、OpenAI、Gemini 等 11 家托管提供商及 llama.cpp/LM Studio/Ollama/vLLM 本地服务器；无遥测、无账号，线程与密钥留在本地。经 Homebrew 或 Cargo 安装，另有 Apple Silicon 桌面应用与 koda exec 无 UI 模式；MCP、AGENTS.md/CLAUDE.md、SKILL.md 文件均有支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 命令默认在内核级沙盒中运行，操作系统强制隔离
- 11 家托管模型提供商与 llama.cpp/LM Studio/Ollama/vLLM 本地服务器可选
- 无遥测、无账号，线程/设置/密钥留在本机
- 提供 MCP 客户端、技能加载与 JSON-RPC 客户端协议供嵌入

## 适用场景

- 在终端里让 agent 修复失败的测试并运行命令
- 用本地模型离线运行编码 agent
- 在脚本与 CI 中通过 koda exec 无 UI 执行任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **Koda is an open-source AI coding agent that keeps its commands in a sandbox,
> L22:  llama.cpp, LM Studio, Ollama or vLLM server.

## 星数曲线

```mermaid
xychart-beta
    title "lijunzh/koda 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-25 17 → 2027-01-02 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7c0ba2f0c5b3` · [字段定义](../../DATASET.md)*
