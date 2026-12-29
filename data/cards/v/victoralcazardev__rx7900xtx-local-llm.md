# victoralcazardev/rx7900xtx-local-llm

⭐ 15 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/victoralcazardev/rx7900xtx-local-llm) · [官网](https://victoralcazar.com) · 个人维护 · 中文 README

**RX 7900 XTX 单卡跑 360K 上下文本地 LLM 的配置与启动器**

面向 AMD Radeon RX 7900 XTX（gfx1100, 24 GB）单卡的本地 LLM 部署仓库：提供经验证的配置文件、Python 启动脚本、预编译 Linux 推理引擎与可复现基准数据。默认方案为 Qwen4-35B-A3B SC117 GGUF 运行在自研 Rust+Vulkan RADV 的 amd-engine 上，360,448 上下文，272 W 功耗墙；附带 Avalon ROCm 回滚方案与 Inkling-2-Mini 备选。启动后暴露 OpenAI/Anthropic 兼容接口于 127.0.0.1:8080。限定单卡单服务器，非多卡、CUDA 或 vLLM/Ollama 指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- amd-engine（Rust+Vulkan RADV）默认路径无需 ROCm runtime，Avalon ROCm 10.2 作为回滚
- 360K q8 KV 上下文配合视觉流式加载，留 2.52 GiB 空余显存，160K 前缀缓存 0.46 s 恢复
- launch.py 启动 OpenAI+Anthropic 兼容服务器，客户端/编码 agent 可直接接入
- 附基准、测试、runbook 与决策记录文档

## 适用场景

- 在 RX 7900 XTX 上本地运行长上下文 LLM 供编码 agent 使用
- 复现或验证单卡 360K 上下文的吞吐与质量基准
- 在 Vulkan RADV 与 ROCm 引擎方案间切换回退

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **360K-context local LLMs on one AMD Radeon RX 7900 XTX (24 GB, gfx1100).** Validated configs, a
> L56: python3 scripts/launch.py              # OpenAI + Anthropic server on http://127.0.0.1:8080

## 星数曲线

```mermaid
xychart-beta
    title "victoralcazardev/rx7900xtx-local-llm 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-02", "2026-12-04", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-29"]
    y-axis "stars" 3 --> 16
    line [4, 6, 11, 12, 14, 15, 14, 15, 15]
```

2026-11-07 4 → 2026-12-29 15（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bbcefb02c155` · [字段定义](../../DATASET.md)*
