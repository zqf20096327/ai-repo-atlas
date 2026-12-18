# newjordan/angelX

⭐ 55 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/newjordan/angelX) · [官网](https://angelx.dev) · 个人维护

**面向编程与研究 agent 的 Rust 终端驾驶舱，本地模型优先**

用 Rust 编写的终端工具，为编码与研究 agent 提供运行环境（harness）：可自动探测 vLLM、llama.cpp、Ollama、LM Studio、SGLang 等本地服务器，也可接入 OpenAI/Anthropic 兼容 API 或 OAuth。核心机制包括内容哈希锚点与 CACHE_LOCK 前缀缓存、内嵌 V8 运行时执行批处理查询、跨会话仓库记忆（Atlas）、可插拔 Cartridges 扩展，以及 /loop、/goal 等自治命令。安装需 Linux x86_64/arm64 或 macOS Apple silicon；从源码构建需 Rust/Cargo、C/C++ 工具链、Node.js、Python 3。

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

- /setup 自动探测 vLLM、llama.cpp、Ollama、LM Studio、SGLang 本地服务器
- 原生 Rust 线缆层直接实现 OpenAI Responses/Chat Completions 与 Anthropic Messages API
- 内嵌 rusty_v8 运行时在进程内执行循环、过滤与批量仓库查询
- 附带原生 Rust GPU 终端 glass，支持 4 个主题实时切换

## 适用场景

- 在本地权重模型上运行编程 agent 修改仓库代码
- 同一会话内混合本地与云端模型协作（/moa 编队）
- 在时间、迭代与 token 限制内让 agent 自治循环执行目标

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6:  The open-source Rust terminal cockpit for coding and research agents — built to unlock local models and outperform 
> L36: - **Local models first:** `/setup` auto-detects **`vLLM`**, **`llama.cpp`**, **`Ollama`**, **`LM Studio`**, and **`

## 星数曲线

```mermaid
xychart-beta
    title "newjordan/angelX 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 44 --> 56
    line [45, 46, 48, 50, 55]
```

2026-12-14 45 → 2026-12-18 55（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `09bc35fdd3d4` · [字段定义](../../DATASET.md)*
