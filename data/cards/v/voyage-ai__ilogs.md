# voyage-ai/ilogs

⭐ 67 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/voyage-ai/ilogs) · [官网](https://voyage-ai.github.io/ilogs/research) · 组织维护

**面向 AI/agent 日志的无损压缩 CLI 与 Python 库**

ilogs 针对日益增多的 agent 日志提出存储、筛选、监控三步规划，当前聚焦第一步：用 LLM 对海量文本日志做压缩。通过自研模型加速 LLM 压缩并支持跨机器解压，提供 CLI 与 Python API，--long 模式换取更高压缩比，归档内记录所用模型，逐帧 CRC32 校验并支持 --verify/--doctor 一致性检查，二进制或极小输入回退到 xz。需要 Python 3.11+ 与 C 编译器，可在 NVIDIA GPU、Apple 芯片 GPU 或 CPU 上运行并产出字节一致的归档。筛选与监控功能尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 压缩加速，跨 NVIDIA GPU/Apple 芯片 GPU/CPU 产出字节一致归档
- --long 模式提升压缩比（14.6 vs 12.7），约慢 7 倍
- 逐帧长度与 CRC32 校验，--verify 与 --doctor 做解码一致性检查
- 文本走模型、二进制或极小输入回退 xz，压缩基于 gptzip（Apache-2.0）

## 适用场景

- 压缩堆积的 agent trace 日志以降低存储成本
- 跨机器无损还原日志（逐字节一致）
- 复现/研究 LLM 文本压缩的基准与微调（research 目录）

## 场景标签

 · 领域:AI 基础设施/日志与可观测性

## 证据(README 行号)

> L7: We will soon be swamped with agent logs, like agent traces recording how swarms built our software or did something 
> L11: LLMs are great at compressing text but slow. ilogs makes that **way faster** (blog post) & makes it work across mac

## 星数曲线

```mermaid
xychart-beta
    title "voyage-ai/ilogs 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 12 --> 72
    line [17, 47, 55, 59, 62, 67]
```

2026-12-17 17 → 2026-12-22 67（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `46b008842c7a` · [字段定义](../../DATASET.md)*
