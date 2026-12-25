# GasYt/GasChronoDAG

⭐ 22 · Go · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/GasYt/GasChronoDAG) · [官网](https://gasyt.github.io/GasChronoDAG/) · 个人维护 · 中文 README

**为 AI/MCP agent 提供确定性录制回放、KV-Cache 诊断与上下文编译的调试工具**

以纯 Go 零 CGO 引擎实现，编译为单二进制 CLI 与离线浏览器 WASM 模块两种形态。核心机制：录制 `.atrace` 时间胶囊（含 LLM 调用、MCP 消息与 Merkle CoW 工作区快照），支持零 token 离线确定性回放与反事实分支；提供 Radix KV-Cache X-Ray 字节级前缀失效诊断、ContextCC 提示编译器（-O0..-O3）以及基于二分与 ddmin 的根因定位。通过 8 工具 MCP stdio server 和 `chronodag install` 一键接入多种 agent 宿主，另提供 JS/TS 与 Python SDK。面向开发多步 agent 的工程师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性录制 `.atrace` 胶囊，离线零 token 回放与并行宇宙分支
- 跨 anthropic/openai/gemini/vllm 四种策略的字节级 KV-Cache 前缀失效诊断
- ContextCC 提示编译器（-O0..-O3）与 $O(\log_2 N)$ Causal Bisect + ddmin 根因定位
- MCP stdio server（8 工具）与 Antigravity/Claude Code/Codex 等宿主一键安装

## 适用场景

- 回放 agent 第 29 步的测试失败而不重新消耗 API token
- 定位提示词中被注入时间戳导致的 KV-Cache 前缀失效
- 对比不同上下文编译级别的 token 成本与 TTFT
- 对长 agent 轨迹做二分定位找出根因步骤

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L15: *Record deterministic `.atrace` time-capsules (LLM + MCP + Merkle CoW workspace), replay & fork parallel agent univ
> L39: ChronoDAG v0.2.0 exposes a **native 8-tool MCP stdio server (`chronodag mcp-serve`)**, an **idempotent cross-host a
> L150: |Capability|**ChronoDAG**|LangSmith / Arize Phoenix|Promptfoo / Eval Suites|Raw Git + Logs|vLLM / SGLang APC|

## 星数曲线

```mermaid
xychart-beta
    title "GasYt/GasChronoDAG 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-24", "2026-12-25"]
    y-axis "stars" 21 --> 29
    line [28, 23, 22, 22]
```

2026-12-10 28 → 2026-12-25 22（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `ffb5f5eeea96` · [字段定义](../../DATASET.md)*
