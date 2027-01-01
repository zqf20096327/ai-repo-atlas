# srcterm/streamlx

⭐ 18 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/srcterm/streamlx) · 个人维护

**Apple Silicon 上 MoE 模型的 SSD 流式推理引擎**

面向 Apple Silicon 的本地推理引擎：将 MoE 检查点的稠密部分留在内存、路由专家按需从 SSD 读取，以提供大于内存的模型服务。默认启动 OpenAI 兼容服务器供编码代理或任意客户端调用，输出与原模型逐 token 一致（validate 命令可校验）。关键机制包括流水线专家预取、查找式草稿、按 rank 驱逐、SSD 提示缓存与内存池限额。限制：macOS 14+、Python 3.11+、一次一个请求、仅本地检查点目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 专家层驻留 SSD、按需读取，可服务数倍于内存的 MoE 检查点
- OpenAI 兼容服务器与 Python API 两种使用方式
- 流水线专家预取与查找草稿；贪心输出不变
- streamlx validate 验证输出与原模型逐 token 一致

## 适用场景

- 在 MacBook 上运行超出内存容量的 MoE 模型给编码代理使用
- 以 OpenAI 兼容接口向本地客户端提供模型服务
- 在受限内存下控制 GPU 工作集并复用跨轮提示缓存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A lightweight SSD-streaming engine for mixture-of-experts models on Apple Silicon.** It serves MoE checkpoints sev
> L13: That is an OpenAI-compatible server on `http://localhost:8080/v1` for a coding agent or any client. The model is a 

## 星数曲线

```mermaid
xychart-beta
    title "srcterm/streamlx 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-19", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 19
    line [11, 12, 15, 16, 17, 18, 18]
```

2026-12-03 11 → 2027-01-01 18（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `50669390654f` · [字段定义](../../DATASET.md)*
