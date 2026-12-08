# kspviswa/pktai

⭐ 30 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/kspviswa/pktai) · [官网](https://pypi.org/project/pktai/) · 个人维护

**给网络分析者的终端 TUI：AI 协助解读 pcap 抓包**

基于 Textual 的终端 TUI 工具，左侧展示数据包及分层详情，右侧为理解抓包上下文的聊天面板；通过 Ollama 运行本地 LLM 解释流量、将自然语言转换为 Wireshark 风格显示过滤器。内置过滤器引擎（tokenizer+parser+evaluator）支持协议词、字段比较与布尔运算，Agentic 路由在 Filter/Packet/Chat 三个 agent 间分发请求。需 Python 3.10+，可不用聊天功能仅做过滤浏览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NL→显示过滤器：自然语言请求自动转换为并应用过滤器
- 本地 LLM 集成：经 Ollama 运行，默认模型 qwen3:latest，可在设置中切换模型
- Agentic Orchestrator 在 Filter、Packet、Chat agent 间路由输入
- Wireshark 风格过滤引擎支持布尔运算与括号，无需调用 LLM 即时生效

## 适用场景

- 打开 pcap 文件并让本地 LLM 总结流量模式
- 用自然语言快速过滤特定协议或端口的包
- 在终端中检查数据包各层字段与原始字节

## 场景标签

 · 领域:网络工具/终端应用

## 证据(README 行号)

> L7: Meet pktai — a modern, Textual-powered TUI that blends Wireshark-like workflows with an AI copilot. Open a pcap, bro
> L74: - **LLM Abstraction**: `LLMService` (OpenAI-compatible) talks to Ollama; switch models easily.

## 星数曲线

```mermaid
xychart-beta
    title "kspviswa/pktai 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-12-07 30 → 2026-12-08 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `fa453b103f24` · [字段定义](../../DATASET.md)*
