# Kenshiro-28/MAGI

⭐ 41 · Python · GPL-3.0 · 推送 2026-10-30 · [GitHub](https://github.com/Kenshiro-28/MAGI) · 个人维护

**本地运行的个人自主 AI agent 对话系统**

基于开源大语言模型的 AI 系统，通过对话界面运行，目标是在消费级硬件上高效运行。关键机制：可定制的 Core Protocol 推理框架、模块化工具链插件（Python 代码执行、网页浏览、SDXL 图像生成）、基于嵌入检索的长期记忆 Codex、Telegram 远程遥控。提供四种 AI 模式：Normal 对话、Mission、NERV 多 agent 协作与 MAGI 全自主执行。模型端使用 llama-cpp-python 加载 GGUF 模型，要求 ChatML 格式且模型输出 <think> 扩展推理。非严格沙箱的代码执行存在安全注意事项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模块化插件工具链：代码执行、网页浏览、图像生成
- 长期记忆 Codex 基于嵌入检索，跨会话保存与复用知识
- NERV 多 agent 模式与 MAGI 全自主模式
- llama-cpp-python 加载任意 ChatML 格式 GGUF 模型

## 适用场景

- 在本地消费级硬件上运行带长期记忆的 AI 助手
- 通过 Telegram 远程遥控个人 AI 系统
- 给 AI 派发任务让其全自主执行
- 配置多个 AI agent 协作完成目标

## 场景标签

`聊天机器人` `AI 助手` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: **MAGI (マギ)** is an advanced AI system powered by open-source large language models. It operates through a conversa
> L13: Key features include a customizable Core Protocol for enhanced reasoning, a modular Toolchain for dynamic tool chai
> L121: This is a fully autonomous mode.

## 星数曲线

```mermaid
xychart-beta
    title "Kenshiro-28/MAGI 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 39 --> 42
    line [40, 41, 41]
```

2026-12-02 40 → 2026-12-31 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `2d64393a62ce` · [字段定义](../../DATASET.md)*
