# radareorg/r2ai

⭐ 551 · C · MIT · 推送 2026-12-02 · [GitHub](https://github.com/radareorg/r2ai) · [官网](https://www.radare.org) · 组织维护

**radare2 的 LLM 逆向分析插件：辅助反编译与代码解释**

为 radare2 提供的两个插件集合：r2ai 为原生 AI 插件，decai 侧重反编译。功能包括自定义角色与提示词、r2pipe 脚本化调用、REPL 与批处理模式、基于 ReAct 与函数调用的自动任务求解、使用本地或远程语言模型（ollama、openai、grok、anthropic 等）、通过内置向量数据库做 RAG，以及将 r2 命令输出嵌入后回答问题。通过 r2pm 安装，API key 经环境变量或配置文件设置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 ReAct 自动模式，用函数调用求解任务
- 可使用本地与远程语言模型（ollama、openai、grok、anthropic 等）
- 内置向量数据库支持 markdown/代码/文本文件的 RAG
- r2pipe 脚本化，支持 repl 与 batch 两种模式

## 适用场景

- 逆向分析时让模型解释当前函数行为
- 用 decai 辅助反编译代码
- 将 r2 命令输出交给模型提问并分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L17: * **r2ai** - native AI plugin for radare2
> L34: * Use local and remote language models (ollama, openai, grok, anthropic, ..)
> L58: - Adds the **r2ai** command to the radare2 shell: `r2 -qc r2ai`

## 星数曲线

```mermaid
xychart-beta
    title "radareorg/r2ai 星数(近 16 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 484 --> 557
    line [490, 491, 536, 537, 538, 539, 542, 543, 544, 545, 546, 547, 548, 549, 551, 551]
```

2026-11-01 490 → 2026-12-04 551（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ceb04c94f0c7` · [字段定义](../../DATASET.md)*
