# STARMEXXX/noleash

⭐ 72 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/STARMEXXX/noleash) · 个人维护

**本地无审查 LLM 一键选型安装工具，接入 Telegram**

面向个人用户的本地模型部署工具：检测硬件与显存/内存，从按 UGI 与 NatInt 双分数排名的无审查模型列表中选出适配机型者，自动安装 Ollama 与模型并调大默认上下文（8K-64K）。提供 Telegram 机器人把本地模型接入手机聊天（模型仍在本地运行，无服务器），可从 X 归档学习用户写作风格生成帖文。模型仅从 huggingface.co 与 ollama.com 以 GGUF 获取；无 GPU 时可在 CPU 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测硬件并自动从 210 个排名模型中选型，安装 Ollama 与模型
- 按剩余内存调整上下文长度（8K-64K），修正 Ollama 4K 默认值
- Telegram 机器人连接本地模型，仅中继文本且不写日志
- 从 X 归档最佳帖学习写作风格

## 适用场景

- 在一台电脑上自动选装并运行适合本机显存的无审查模型
- 通过 Telegram 随时与本地模型对话
- 让模型模仿自己的语气写帖文
- 为编程代理配置本地模型

## 场景标签

`聊天机器人` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L15: Cloud assistants refuse or hedge on plenty of harmless questions, and every chat goes to their servers. Running an 
> L42: That's it. noleash checks your hardware, picks the best uncensored model that fits, installs Ollama and the model, 
> L190: noleash is built on top of **all-uncensored-ai** by @0xCodila (MIT): the hardware detection, model list and instal

## 星数曲线

```mermaid
xychart-beta
    title "STARMEXXX/noleash 星数(近 14 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 25 --> 76
    line [29, 57, 61, 62, 64, 65, 66, 67, 68, 69, 70, 71, 72, 72]
```

2026-12-13 29 → 2027-01-02 72（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `4ac59fa0a1a6` · [字段定义](../../DATASET.md)*
