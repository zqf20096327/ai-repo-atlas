# radareorg/r2ai

⭐ 560 · C · MIT · 推送 2026-12-21 · [GitHub](https://github.com/radareorg/r2ai) · [官网](https://www.radare.org) · 组织维护

**radare2 的 LLM 逆向分析插件，解释代码与解答问题**

radare2 逆向工程框架的 AI 插件集，包含原生插件 r2ai 与侧重反编译的 r2js 插件 decai。在 radare2 shell 中以 r2ai 命令运行，提供 repl 与批处理两种模式，支持自定义角色与提示词、ReAct 自动模式（函数调用解任务）、通过 r2pipe 脚本化调用，并可嵌入 r2 命令输出提问。可接入本地与远程语言模型，支持基于本地 Markdown 文档的检索问答（默认关闭）。经 r2pm 安装。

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

- 在 radare2 shell 内以 r2ai 命令调用 LLM，支持 repl 与批处理模式
- 支持 ReAct 自动模式，通过函数调用解决任务
- 可接入本地与远程模型（ollama、openai、grok、anthropic 等）
- 基于本地 Markdown/文本文档的检索问答（默认关闭，可开启）

## 适用场景

- 逆向分析时解释当前函数或设备用途
- 对 r2 命令输出内容进行提问分析
- 自动化 radare2 逆向工作流任务

## 场景标签

`网络安全` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L17: * **r2ai** - native AI plugin for radare2
> L34: * Use local and remote language models (ollama, openai, grok, anthropic, ..)
> L60: - Adds the **r2ai** command to the radare2 shell: `r2 -qc r2ai`

## 星数曲线

```mermaid
xychart-beta
    title "radareorg/r2ai 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 546 --> 561
    line [547, 548, 549, 551, 552, 553, 554, 555, 556, 557, 558, 559, 560, 560]
```

2026-11-27 547 → 2026-12-26 560（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f9f90c3e7d9e` · [字段定义](../../DATASET.md)*
