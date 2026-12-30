# WFekik/HermOS-IDE

⭐ 14 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/WFekik/HermOS-IDE) · [官网](https://hermos.is-a.dev/) · 个人维护

**本地优先的 AI agent 桌面 IDE：代码与数据不出设备**

内置自主编码 agent 的桌面代码编辑器，全部运行在本地：文件编辑、终端命令、无头浏览器预览、文档生成均在本机执行，状态与嵌入存储于本地 SQLite。模型接入采用 BYOK 模式，支持 OpenAI、Anthropic、Groq、Mistral、Together、OpenRouter、NVIDIA NIM 及通过 Ollama 的本地离线推理；API 密钥以 AES-256-GCM 加密落盘。提供 Chat/Architect/Agent 三种模式与并行 DAG 子 agent。无强制账号、无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行 DAG 子 agent 同时调查代码库、写测试、修复诊断
- MCP 完整客户端与服务器端支持
- BYOK 接入多家云端及 Ollama 本地离线推理
- Office Studio 从自然语言生成 .pptx/.docx/PDF

## 适用场景

- 在本地离线环境下用 AI agent 修改和测试代码
- 以自有 API 密钥接入多家模型服务商进行编码
- 从自然语言提示生成演示文稿与文档报告

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: HermOS IDE is a next-generation desktop code editor with a built-in autonomous coding agent. It runs entirely on yo
> L19: - **Autonomous Coding Subagents** — Parallel DAG worker trees investigate codebases, write unit tests, and resolve 

## 星数曲线

```mermaid
xychart-beta
    title "WFekik/HermOS-IDE 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-18", "2026-12-30"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-01 12 → 2026-12-30 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `52116a2696ec` · [字段定义](../../DATASET.md)*
