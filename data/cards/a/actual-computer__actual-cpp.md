# actual-computer/actual-cpp

⭐ 72 · C++ · MIT · 推送 2026-12-21 · [GitHub](https://github.com/actual-computer/actual-cpp) · [官网](https://actual.inc) · 组织维护

**面向 Actual 客户端的 llama.cpp 本地推理引擎分支**

Actual Computer 维护的 llama.cpp 分支，作为 Actual 客户端在 Mac（Apple silicon）、DGX Spark 与消费级 NVIDIA 显卡上的推理引擎。分支保留上游全部提交并定期合并，CI 校验差异清单。新增内容包括 NVIDIA/Apple GPU 定制内核（int8 GEMM、融合 GEMM、flash attention 变体）、共享 KV cache 的长上下文多流处理、actual-server 管理接口（speculative decoding、严格显存适配）与若干上游未有的修复。随 Actual 客户端分发安装脚本，另有源码构建路径，无独立预编译包或 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 保留上游全部提交原始 hash，双向可 merge/cherry-pick，CI 校验差异完整性
- NVIDIA 与 Apple GPU 定制内核：int8 GEMM、融合 GEMM、跳过遮蔽 KV 块的 flash attention
- actual-server 提供 /v1/responses 存储、推测解码策略与 --fit-strict 严格显存适配
- 提供 fork-delta.sh 列出与任意上游提交的差异

## 适用场景

- 在 Mac 或 NVIDIA 显卡上通过 Actual 客户端获得本地 OpenAI 兼容 API
- 需要 DGX Spark 与 RTX Blackwell 上的定制 CUDA/Metal 内核
- 需要一个可追溯上游差异的 llama.cpp 分支作为嵌入引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: **The inference engine inside the Actual client.**
> L9: actual-cpp is Actual Computer's fork of llama.cpp. It is the engine the Actual
> L17: actual-cpp ships inside the Actual client, which installs the engine, downloads models and serves

## 星数曲线

```mermaid
xychart-beta
    title "actual-computer/actual-cpp 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 65 --> 73
    line [66, 71, 72]
```

2026-12-20 66 → 2026-12-22 72（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f750cf885e70` · [字段定义](../../DATASET.md)*
