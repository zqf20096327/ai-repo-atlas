# Mingbird/Mingbird-agent

⭐ 40 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Mingbird/Mingbird-agent) · 个人维护 · 中文 README

**本地优先 agent 工具：让 2–9B 小模型在你已有的电脑上完成任务**

面向 Windows（Linux/macOS 实验性）的本地 agent 应用，默认连接 Ollama，也支持 LM Studio、llama-server、vLLM 等 OpenAI 兼容本地引擎，用 2–9B 小模型执行写代码跑测试、整理文件、网页调研、数据分析、调用 MCP 工具等任务。机制上针对小模型缺陷做了工程补偿：自动回滚备份、重复调用拦截、防循环、上下文预算控制、语言自适应回复；提供一键断网零外发模式、内置语音输入、双语文本/浏览器界面。附公开基准与论文，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键离线模式：本地模型推理，Web 工具不进入提示词，零外发
- 17 个内置 skills 与 MCP 工具支持，自带 Python 运行时无需安装 Office
- 针对小模型的防循环/重复拦截/自动备份回滚等 harness 机制
- 公开 288 单元基准矩阵与两篇论文，763 个测试的回归套件

## 适用场景

- 在没有独显的笔记本上用本地小模型跑代码与文件整理任务
- 要求任务数据不出本机的离线 agent 使用
- 用中文/英文语音输入驱动本地 agent

## 场景标签

`数据分析` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A local-first agent harness that finishes real tasks on the machine you already own — 2–9B models on integrated gr
> L50: - **Real tasks**: write code and run the tests, organize files, web research, analyze data, call MCP tools.
> L58: - **Multiple local engines** — Ollama is the default (auto-started, keep-alive, thinking tri-state), and any OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "Mingbird/Mingbird-agent 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-12-02", "2026-12-04", "2026-12-07"]
    y-axis "stars" 21 --> 41
    line [22, 26, 27, 28, 30, 32, 33, 35, 36, 37, 39, 40, 40]
```

2026-11-07 22 → 2026-12-07 40（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `54fe71019b88` · [字段定义](../../DATASET.md)*
