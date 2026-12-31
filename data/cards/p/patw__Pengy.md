# patw/Pengy

⭐ 17 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/patw/Pengy) · [官网](https://pengy.catbee.ca) · 个人维护

**本地优先的 LLM agent 工具集，提供桌面/CLI/Web 三种界面**

Pengy 是运行在本机的 LLM agent：默认连接本地 Ollama 的 OpenAI 兼容端口，也可对接 llama.cpp、vLLM、LM Studio 或任意托管 OpenAI 兼容 API。它为模型提供 16 个内置工具（读写文件、执行 bash/Python、搜索网页、抓取 URL、正则检索代码等），每轮可串联多次工具调用，并支持三种工具确认模式。提供 Qt6 桌面 GUI、终端 REPL（含单次执行模式）与浏览器 Web UI，三者共享核心、工具、历史与配置。Python 版经 pip/uv 安装，Rust/C++ 版提供 AppImage/deb/dmg/zip 构建包。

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

- 16 个内置工具覆盖文件读写、代码执行、网页搜索与 URL 抓取（Windows 另含 PowerShell）
- 桌面 GUI、CLI、Web UI 三种界面共享同一 agent 核心、工具与配置
- 默认指向本地 Ollama 端点，无需 API key
- Tasks 模板支持 %placeholder% 占位符与 Skills 本地扩展

## 适用场景

- 在本地模型上运行具备文件与代码操作能力的 agent
- 通过单次执行模式把 agent 调用嵌入脚本流程
- 在手机浏览器上访问部署于服务器的个人 agent

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Pengy is an LLM agent that runs on your own machine. It defaults to a **local server** — Ollama's OpenAI-compatible
> L143: - **Local-first** — Defaults to a local Ollama endpoint (no API key, no account). Also works with llama.cpp, vLLM,

## 星数曲线

```mermaid
xychart-beta
    title "patw/Pengy 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-21", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 12 --> 18
    line [14, 13, 14, 15, 17, 17]
```

2026-12-02 14 → 2026-12-31 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `79e186e9e826` · [字段定义](../../DATASET.md)*
