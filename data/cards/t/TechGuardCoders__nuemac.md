# TechGuardCoders/nuemac

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/TechGuardCoders/nuemac) · [官网](https://techguardcoders.github.io/nuemac/) · 组织维护

**面向 16GB Apple Silicon Mac 的本地 LLM 推理引擎**

Nuemac 是运行在内存紧张的 Apple Silicon Mac 上的本地 LLM 引擎，在本机以 OpenAI 兼容 API 提供服务，支持最多 4 个并发请求与图像输入，服务器仅监听 loopback。底层基于 MLX，为每个支持的模型设计专属 KV-cache 布局与 Metal kernel；当前支持 Inkling 2 Mini 的多个量化构建（16 GB 默认构建与 24 GB 的 256K 构建安装器按内存自动选择）。安装走 curl 安装脚本，附带 bench 基准命令，原始测试结果存于 results/ 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 16 GB M4 Mac mini 上以 96K 上下文运行 Inkling 2 Mini 并支持图像输入
- 连续批处理最多同时处理 4 个请求，保留每会话 KV 缓存使后续轮次只读取新增 token
- 针对每个模型家族自研 Metal kernel 与缓存布局（滑动窗口缓存、8-bit KV）
- 服务器仅监听 127.0.0.1，无账户、无遥测、无按 token 计费

## 适用场景

- 在 16 GB Mac mini 上本地私有部署长上下文 LLM 服务
- 为本地 agent 提供多轮会话缓存复用的推理后端
- 对隐私有要求的文档与截图图像问答

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Nuemac gives the Mac you already own a new life as a private AI machine. It's a local LLM engine for
> L9: OpenAI-compatible API on your own machine. **Up to 4 users or agents at once** (continuous batching: 37 tok/s total
> L13: Under the hood it runs on MLX, with its own KV-cache layouts and Metal

## 星数曲线

```mermaid
xychart-beta
    title "TechGuardCoders/nuemac 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-04 3 → 2026-12-20 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e48f521438a0` · [字段定义](../../DATASET.md)*
