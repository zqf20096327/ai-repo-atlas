# DevDock-AI/Speedy

⭐ 156 · C++ · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/DevDock-AI/Speedy) · 组织维护

**消费级 GPU 上的本地 LLM 推理引擎，提供 OpenAI/Anthropic 兼容 API**

Speedy 是 Strata 的调优分支，面向消费级 NVIDIA 显卡运行大型开放权重模型，通过 OpenAI 与 Anthropic 兼容 API 对外服务，现有编码客户端只需改 base URL 即可接入。支持 Qwen4-35B-A3B、Qwen3.8-Flash-Next（125B）、Inkling 2 Mini 等模型，长上下文最高 1M（实验性），带 MTP 起草器、工具调用修复与循环检测。README 中所有测速数据基于两块 RTX 3080；许可证为 Personal & Non-Commercial，商业使用需书面许可；AMD HIP 路径可编译但未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 与 Anthropic 兼容 API，客户端改 base URL 即可接入
- 支持最长 1M（实验性）上下文，含 MTP 起草器与图片输入
- 服务端修复工具调用解析并检测 agent 循环
- 按显卡型号提供实测配置（configs/cards/）

## 适用场景

- 在两张消费级 RTX 显卡上本地运行 125B MoE 模型
- 给现有编码 agent（OpenCode/Claude Code 等）换本地 base URL
- 长文档/长会话场景下的本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: Speedy is a measured, tuned fork of Strata. It runs large open-weight models
> L17: on consumer NVIDIA cards and serves them over the OpenAI and Anthropic APIs, so the coding agent you already use
> L144: - 🔌 **Drop-in API.** OpenAI- and Anthropic-compatible, images in chat included.

## 星数曲线

```mermaid
xychart-beta
    title "DevDock-AI/Speedy 星数(近 24 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 11 --> 169
    line [24, 54, 59, 60, 61, 62, 69, 77, 76, 79, 82, 104, 132, 134, 137, 140, 144, 145, 147, 148, 149, 150, 152, 156]
```

2026-11-02 24 → 2026-12-06 156（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `1959a124df3c` · [字段定义](../../DATASET.md)*
