# FutureMLS-Lab/FlashStates

⭐ 452 · Python · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/FutureMLS-Lab/FlashStates) · [官网](https://flashstates.ai/) · 组织维护

**面向 Agent 式 LLM 推理的混合状态管理 vLLM 扩展**

FlashStates 针对 Agent 式推理中每轮重发增长上下文的场景，在混合注意力/线性注意力或状态空间层模型上提供任意位置的循环检查点保存（ASC），配合成本感知的状态与 KV 块联合准入/驱逐策略，并可选接入 Mooncake 主机内存存储层。仓库以 fork 的 vLLM 与 Mooncake 子模块、B200/GB300 预构建容器镜像和可复现基准脚本形式提供，客户端沿用 vLLM 的 OpenAI 兼容 API，无接口改动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意 token 位置保存循环检查点，下一轮从上一轮精确结尾恢复
- 检查点与所需 KV 块按 prefill 节省成本联合准入与驱逐，无需按负载调参
- 可选 Mooncake 存储层，将完成请求的混合状态写入主机内存
- 提供 B200 与 GB300 容器镜像及基准复现脚本

## 适用场景

- 运行 Claude Code 类编码 Agent 的长会话推理服务
- 在混合注意力/状态空间模型上部署 vLLM 推理
- 复现论文中的多并发会话基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Unlocking Flexible Hybrid State Management for Agentic LLM Inference
> L36: - **FlashStates' vLLM** (FutureMLS-Lab/vllm, vLLM v0.33.0) and
> L111: Clients use vLLM's OpenAI-compatible API unchanged. docs/what-flashstate-changes.md explains each FlashStates flag

## 星数曲线

```mermaid
xychart-beta
    title "FutureMLS-Lab/FlashStates 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 390 --> 457
    line [395, 404, 415, 422, 423, 425, 426, 427, 448, 450, 452, 451, 452, 452]
```

2026-12-04 395 → 2027-01-02 452（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a6873e35d4c3` · [字段定义](../../DATASET.md)*
