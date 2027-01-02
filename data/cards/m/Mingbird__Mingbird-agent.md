# Mingbird/Mingbird-agent

⭐ 55 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Mingbird/Mingbird-agent) · 个人维护 · 中文 README

**面向 2–9B 本地模型的 Windows agent harness，一键断网**

本地优先的 agent harness：在集成显卡与 16–32 GB 内存的笔记本上运行 2–9B 开源模型执行编码、文件整理、网页检索、数据分析、MCP 工具调用等任务。机制围绕小模型缺陷补偿：测试自动回喂失败定位、修改自动备份与回滚、反循环分级拦截、按类别加载工具并冻结 prompt 开销、多级思考深度、离线三级语言检测。引擎默认 Ollama，兼容任意 OpenAI-compatible 本地服务器，支持 LM Studio、llama.cpp 桌面端、llama-server、vLLM 等。提供安装包与源码运行，Web UI 与 AI Studio 为实验性功能。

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

- 针对小模型的 harness 补偿机制：测试回喂、自动备份回滚、反循环阶梯
- 一键离线模式，构造上零外发连接，数据不出本机
- 支持 Ollama 及 LM Studio/llama-server/vLLM 等 OpenAI-compatible 本地引擎
- 内置多模态 AI Studio，接入本地图像/视频/TTS/STT/翻译服务

## 适用场景

- 在无独立显卡的笔记本上让 2–9B 模型完成本地编码任务
- 需要数据不出本机的离线 agent 工作流
- 接入本地 MCP 工具与技能扩展
- 用本地多模态服务编排文本 AI 工作流

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A local-first agent harness that finishes real tasks on the machine you already own — 2–9B models on integrated gr
> L40: Nothing is hardcoded: the engine, endpoint, GPU environment variables, and model aliases are detected at runtime or
> L44: Mainstream agent frameworks are designed for large cloud models. Feed them a 2B local model and everything from the

## 星数曲线

```mermaid
xychart-beta
    title "Mingbird/Mingbird-agent 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 38 --> 56
    line [39, 40, 41, 43, 44, 45, 46, 47, 49, 50, 52, 55, 55]
```

2026-12-03 39 → 2027-01-02 55（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6b61e1d5f9e6` · [字段定义](../../DATASET.md)*
