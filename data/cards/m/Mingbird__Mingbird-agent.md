# Mingbird/Mingbird-agent

⭐ 55 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Mingbird/Mingbird-agent) · 个人维护 · 中文 README

**本地优先的 agent 运行框架：让 2–9B 小模型在普通电脑上完成任务**

面向 Windows/Linux/macOS 的本地优先 agent 框架（harness），以 Ollama 为默认引擎，也支持 OpenAI 兼容本地服务器。针对 2–9B 小模型设计机制：自动备份回滚、重复调用拦截与上下文重置、按类别加载工具、五级思考深度选择、任务/聊天分层与意图判定、五环安全网。带一键断网模式、双语 UI、语音输入、17 个内置技能与 MCP 支持，测试套件含 838 个测试且不依赖在线后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Ollama 默认引擎与多种 OpenAI 兼容本地服务器（LM Studio、llama-server 等）
- 一键断网模式：仅本地模型，零出站连接
- 重复命令拦截、上下文重置、自动备份回滚等小模型适配机制
- 17 个内置技能与 MCP 工具接入，捆绑 Python 运行时

## 适用场景

- 在只有集成显卡和 16–32GB 内存的笔记本上本地运行 agent
- 断网环境下用本地小模型完成编码/文件整理/数据分析任务
- 接入 MCP 工具并通过语音或中文/英文界面交互

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A local-first agent harness that finishes real tasks on the machine you already own — 2–9B models on integrated gr
> L50: - **Real tasks**: write code and run the tests, organize files, web research, analyze data, call MCP tools.
> L60: - **Multiple local engines** — Ollama is the default (auto-started, keep-alive, five-level thinking depth), and any

## 星数曲线

```mermaid
xychart-beta
    title "Mingbird/Mingbird-agent 星数(近 13 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 36 --> 56
    line [37, 39, 40, 41, 43, 44, 45, 46, 47, 49, 50, 52, 55]
```

2026-12-01 37 → 2026-12-31 55（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `823d9c017ef1` · [字段定义](../../DATASET.md)*
