# radareorg/r2ai

⭐ 555 · C · MIT · 推送 2026-12-17 · [GitHub](https://github.com/radareorg/r2ai) · [官网](https://www.radare.org) · 组织维护

**radare2 逆向工程工具的 LLM 插件，辅助反编译与分析**

为 radare2 提供的两个插件：r2ai（原生 AI 插件）与 decai（侧重反编译的 r2js 插件），将 LLM 接入逆向工作流。支持自定义角色与提示词、r2pipe 脚本化、REPL 与批处理模式、ReAct 函数调用自动执行任务，内置向量数据库支持对 markdown/代码/文本文件做 RAG，并可将 r2 命令输出嵌入后提问。通过 r2pm 安装，API key 经环境变量或配置文件设置。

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

- ReAct 模式通过函数调用自动解决任务
- 本地与远程模型均可接入（ollama、openai、anthropic 等）
- 内置向量数据库，对 markdown/代码/文本做 RAG
- 经 r2pm 安装，提供 r2ai 命令与 r2pipe 脚本化接口

## 适用场景

- 在 radare2 中用自然语言解释当前分析的函数
- 借助 LLM 辅助反编译与去混淆分析
- 对恶意软件样本做 AI 辅助分析
- 将 r2 命令输出交给模型回答问题

## 场景标签

`RAG` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: * **r2ai** - native AI plugin for radare2
> L34: * Use local and remote language models (ollama, openai, grok, anthropic, ..)

## 星数曲线

```mermaid
xychart-beta
    title "radareorg/r2ai 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-17"]
    y-axis "stars" 543 --> 555
    line [544, 545, 546, 547, 548, 549, 551, 552, 553, 554]
```

2026-11-18 544 → 2026-12-17 554（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9ed9d52cf969` · [字段定义](../../DATASET.md)*
