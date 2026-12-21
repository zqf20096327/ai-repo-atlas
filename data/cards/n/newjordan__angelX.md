# newjordan/angelX

⭐ 56 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/newjordan/angelX) · [官网](https://angelx.dev) · 个人维护

**面向编码与研究 agent 的 Rust 终端驾驶舱，主打本地模型**

用 Rust 编写的终端应用，将本地开源模型接入编码与研究 agent 工作流。提供本地运行时自动探测（/setup）、OpenAI/Anthropic 兼容线路的原生实现、会话中途热切换模型、KV/提示缓存保留、V8 内嵌运行时执行批量仓库查询，以及 /loop 自主循环与测试验证回执。安装脚本支持 Linux x86_64/arm64 与 Apple silicon macOS，也可从源码构建；核心体积约 43–69 MB，含内置 GPU 终端 glass，Delve 副本为可选组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /setup 自动探测 vLLM、llama.cpp、Ollama、LM Studio、SGLang 本地服务器
- 原生实现 OpenAI Responses/Chat Completions 与 Anthropic Messages API，无需第三方代理
- V8 内嵌运行时（code_mode）在进程内执行循环与批量仓库查询
- /loop 自主运行并受时间、迭代与 token 上限约束，每轮输出验证回执

## 适用场景

- 在本地 vLLM/Ollama 服务器上运行编码 agent 修改仓库代码
- 在同一会话中热切换云端 API 与本地模型
- 运行长时自主循环并输出带时限与验证的执行回执

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  The open-source Rust terminal cockpit for coding and research agents — built to unlock local models and outperform 
> L37: - **Local models first:** `/setup` auto-detects **`vLLM`**, **`llama.cpp`**, **`Ollama`**, **`LM Studio`**, and **`
> L116: **Works with any model in the world** — OAuth where approved/supported (ChatGPT & Grok plans), any API key or Open

## 星数曲线

```mermaid
xychart-beta
    title "newjordan/angelX 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 44 --> 57
    line [45, 46, 48, 50, 55, 56, 56]
```

2026-12-14 45 → 2026-12-21 56（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `950d1227535e` · [字段定义](../../DATASET.md)*
