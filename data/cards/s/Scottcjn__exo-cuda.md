# Scottcjn/exo-cuda

⭐ 90 · Python · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Scottcjn/exo-cuda) · [官网](https://rustchain.org) · 个人维护

**为 exo 恢复 NVIDIA CUDA 的分布式 LLM 推理 fork**

exo 的 fork，原版聚焦 Apple Silicon（MLX），此项目通过 tinygrad 后端恢复 NVIDIA CUDA 支持，使 LLM 可跨多台 NVIDIA GPU 服务器分布式推理。节点通过 UDP 广播自动发现，无需手动配置，也可用 peers.json 手动指定节点；对外提供 ChatGPT 兼容的 HTTP API。限制方面：要求 Ubuntu/Debian、Python 3.10+、NVIDIA 驱动 525+、CUDA 12.0+，每节点至少 8GB 显存；文档以 Tesla V100/M40 与 RTX 3090 的实测记录为主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 tinygrad 在 NVIDIA GPU 上运行 exo 分布式推理
- 多节点 UDP 广播自动发现，支持 peers.json 手动配置
- 提供 ChatGPT 兼容 API（/v1/chat/completions）
- 附实测硬件清单与故障排查 FAQ

## 适用场景

- 把多台 NVIDIA GPU 服务器组成集群运行大模型
- 在 Tesla V100/M40 等旧卡上跑分布式推理
- 用 OpenAI 兼容 API 接入本地 LLM 服务

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: The original exo focuses on Apple Silicon (MLX). This fork restores **full NVIDIA CUDA support** via tinygrad:
> L79: **That's it!** Nodes auto-discover via UDP broadcast. No manual configuration.
> L115: exo provides a **ChatGPT-compatible API**:

## 星数曲线

```mermaid
xychart-beta
    title "Scottcjn/exo-cuda 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-19", "2027-01-01"]
    y-axis "stars" 89 --> 92
    line [90, 91, 90, 90]
```

2026-12-03 90 → 2027-01-01 90（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `5241c9252630` · [字段定义](../../DATASET.md)*
