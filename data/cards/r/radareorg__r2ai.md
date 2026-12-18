# radareorg/r2ai

⭐ 555 · C · MIT · 推送 2026-12-17 · [GitHub](https://github.com/radareorg/r2ai) · [官网](https://www.radare.org) · 组织维护

**radare2 的 LLM 插件：逆向分析中直接问答与任务执行**

为 radare2 提供两个 AI 插件：r2ai（原生插件）与 decai（r2js 插件，侧重反编译）。在 r2 shell 中注入 r2ai 命令，支持自定义角色与提示词、CLI 或 r2 提示符下的 repl/批处理模式、ReAct 函数调用自动解题，可接本地与远程语言模型，并支持对本地 Markdown 文档做检索问答（默认关闭）。通过 r2pm 安装，API key 经环境变量或配置文件设置。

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

- r2ai 与 decai 两个 radare2 插件，decai 侧重反编译
- ReAct 自动模式通过函数调用完成任务
- 支持本地与远程语言模型（ollama、openai、grok、anthropic 等）
- 本地 Markdown 文档检索问答，可自定义 data.path

## 适用场景

- 逆向分析中直接向模型询问当前函数的行为
- 用自动模式让模型调用工具完成分析任务
- 基于本地文档离线查询 r2ai 与 radare2 用法

## 场景标签

`网络安全` `AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: * **r2ai** - native AI plugin for radare2
> L33: * Support Automatic (ReAct) mode to solve tasks using function calling
> L34: * Use local and remote language models (ollama, openai, grok, anthropic, ..)

## 星数曲线

```mermaid
xychart-beta
    title "radareorg/r2ai 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-17", "2026-12-18"]
    y-axis "stars" 544 --> 556
    line [545, 546, 547, 548, 549, 551, 552, 553, 554, 555]
```

2026-11-19 545 → 2026-12-18 555（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5f564fa41e1a` · [字段定义](../../DATASET.md)*
