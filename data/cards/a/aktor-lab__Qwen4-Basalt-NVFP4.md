# aktor-lab/Qwen4-Basalt-NVFP4

⭐ 45 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4) · 个人维护

**面向 Blackwell GPU 用户的 Qwen4-35B NVFP4 本地部署配方**

为 Qwen4-35B-A3B NVFP4 模型在 Basalt 推理引擎上运行提供可复现的部署配方与配置：按 NVIDIA Blackwell GPU 档位（16 GB 消费卡至 DGX Spark GB10）划分分支与启动参数，提供源码构建步骤、预构建 .basalt 权重包下载与 SHA-256 校验、safetensors 转换备选路径，并附带 OpenAI 兼容服务器的启动与 aktor-verify 基准验证流程。附带一份可直接粘贴给编码 Agent 的自动安装提示词。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 GPU 档位划分的 Basalt 分支与启动 tier 配置（16 GB 至 96 GB 及多卡）
- 预构建 .basalt 权重包下载、SHA-256 校验与磁盘上已有包复用检测
- 提供可粘贴给 Claude Code/Codex 等编码 Agent 的自动安装提示词
- aktor-verify 一条命令测量并输出带签收凭证的基准报告

## 适用场景

- 在 RTX 5090 等 Blackwell 显卡上本地部署 Qwen4-35B-A3B NVFP4 并启动 OpenAI 兼容 API
- 复现文档中标注 tok/s 的基准吞吐结果
- 让编码 Agent 按提示词自动完成构建、下载权重并启动服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: # Qwen4-35B-A3B NVFP4 on Basalt (NVIDIA Blackwell `sm_120` & `sm_121`)
> L20: > **Requirement:** Basalt is built specifically for **NVIDIA Blackwell (`sm_120` / `sm_121`) + CUDA Toolkit 13.0+**

## 星数曲线

```mermaid
xychart-beta
    title "aktor-lab/Qwen4-Basalt-NVFP4 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-07"]
    y-axis "stars" 33 --> 46
    line [34, 45]
```

2026-12-06 34 → 2026-12-07 45（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `45a4f408b80d` · [字段定义](../../DATASET.md)*
