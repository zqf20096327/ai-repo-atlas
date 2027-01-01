# jinaths/amd-igpu-llm-guide

⭐ 3 · Shell · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jinaths/amd-igpu-llm-guide) · 个人维护

**AMD 核显本地跑 LLM 的实测调优指南**

面向 Ryzen 7040/8040 级 32GB 迷你主机/笔记本的实测指南：以 llama.cpp（Vulkan/RADV）为核心，在 Radeon 780M/gfx1103 上运行与调优大语言模型，配合 llama-swap 提供统一 OpenAI 兼容端点、Open WebUI 提供聊天页。收录每一步的实测数字（生成/提示速度、GSM8K 抽检）、构建与基准脚本、GTT 显存上限调整、MTP 投机解码、失败尝试清单及版本与单机局限说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全流程实测脚本：构建 llama.cpp、基准矩阵、质量抽检（GSM8K/代码/工具调用）
- GTT 内存上限调整、MTP 投机解码、flash attention 等调优步骤及量化收益
- llama-swap 单端点多模型按需换入换出，Open WebUI 聊天页
- 记录无效尝试与局限：单台参考机、数字随版本过期

## 适用场景

- 在 AMD 核显迷你主机上部署家庭局域网可用的本地 LLM 服务
- 为 32GB 内存选择能跑得动且质量合格的模型
- 复现或对比自己的 Vulkan/ROCm 基准数字

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L9: **A measured guide to running and tuning large language models on AMD iGPUs (Radeon 780M,
> L15: that took it from a first 24 tok/s to that, with every number measured, the scripts used
> L123: Assumes Ubuntu 24.04 (or Debian-based) on an AMD iGPU box with 32 GB RAM. Adjust sizes for

## 星数曲线

```mermaid
xychart-beta
    title "jinaths/amd-igpu-llm-guide 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b6df09950553` · [字段定义](../../DATASET.md)*
