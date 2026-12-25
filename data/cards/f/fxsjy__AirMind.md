# fxsjy/AirMind

⭐ 11 · Zig · MIT · 推送 2026-12-19 · [GitHub](https://github.com/fxsjy/AirMind) · 个人维护

**在 16GB Apple Silicon 上零依赖运行 Qwen 本地编码代理**

用 Zig 与 Apple Metal shader 从零实现的本地推理引擎，编译为单个原生二进制，无 Python/PyTorch/llama.cpp 等外部运行时依赖。默认以内置编码与 Web 代理模式启动，提供 10 个内置工具（文件读写、grep、web_search 等）与交互式审批机制；同时提供 OpenAI 兼容 HTTP 服务器（`airmind serve`），支持 SSE 流式与 tool_calls。针对 16–48+ GiB 统一内存提供 IQ2/4-bit 多档量化与 KV 缓存策略。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制零外部运行时依赖，内置进程内编码代理（10 个工具）
- 13 种 GGML 量化格式支持，与 libggml 位精确一致
- OpenAI 兼容 HTTP 服务器，支持 SSE 流式与 tools/tool_calls
- 磁盘持久化 KV+GDN 前缀缓存，重复启动约 15–55 ms 恢复

## 适用场景

- 在 16GB MacBook 上本地跑 Qwen 编码代理改代码
- 需要无需 API key 的本地 web_search 与代码检索代理
- 通过 OpenAI 兼容接口把本地模型接入现有工具链

## 场景标签

`编码 Agent` `推理引擎` `模型量化` · 领域:编码与开发

## 证据(README 行号)

> L3: **Zero-dependency Zig + Apple Metal GPU inference engine and built-in local coding agent for Qwen4-35B-A3B — enginee
> L7: AirMind compiles to a single native binary with **zero external runtime dependencies** (no Python runtime required f

## 星数曲线

```mermaid
xychart-beta
    title "fxsjy/AirMind 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-25"]
    y-axis "stars" 3 --> 12
    line [4, 5, 8, 10, 11, 11]
```

2026-12-07 4 → 2026-12-25 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `082b8c294c66` · [字段定义](../../DATASET.md)*
