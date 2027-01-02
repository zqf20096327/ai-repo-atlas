# merlinwarage/LlamaC

⭐ 22 · C · MIT · 推送 2026-12-31 · [GitHub](https://github.com/merlinwarage/LlamaC) · [官网](https://merlinw.org) · 个人维护 · 中文 README

**纯 C 编写的 Windows 本地 LLM 聊天客户端，便携单文件**

面向 Windows 10/11 的本地 AI 模型聊天应用，用纯 C 编写，单个约 4 MB 的便携 exe，无安装器、无运行时依赖。为 llama.cpp 的 llama-server 设计，也支持 Ollama、Strata 及 OpenAI 兼容云端 API。功能覆盖流式回复、多模态附件、图表绘制、文件与命令的 Agent 工具、MCP 与 Agent Skills、长期记忆、文档夹检索，以及面向小本地模型的上下文自动压缩与工具集裁剪。部分高级采样功能仅在 llama.cpp 后端可用。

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

- 单文件便携 exe，无依赖，内存约 4 MB
- Agent 工具：读写文件、运行命令，逐文件 diff 展示与备份撤销
- 支持 MCP 服务器、Agent Skills 与辅助 agent 自检
- 多后端：llama-server、Ollama、Strata、OpenAI 兼容云 API

## 适用场景

- 在本地运行 GGUF 模型进行日常聊天与文档问答
- 让模型在受控文件夹中读写代码并执行测试
- 通过 Copilot 快捷键在任意程序上翻译/摘要选中文本

## 场景标签

`聊天机器人` `文档问答` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A small, fast Windows chat app for local AI models, written in pure C.**
> L5: LlamaC is one portable `.exe`: no installer, no runtime, no built-in browser, and about 4 MB of memory. It is made f

## 星数曲线

```mermaid
xychart-beta
    title "merlinwarage/LlamaC 星数(近 10 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 13 --> 23
    line [14, 16, 18, 17, 18, 19, 20, 21, 22, 22]
```

2026-12-16 14 → 2027-01-02 22（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `bfb68fbd7fea` · [字段定义](../../DATASET.md)*
