# seanyourhighness/L0xRE-BeeLLama-Low

⭐ 33 · Cuda · 推送 2026-12-06 · [GitHub](https://github.com/seanyourhighness/L0xRE-BeeLLama-Low) · [官网](https://github.com/seanyourhighness/L0xRE-BeeLLama-Low/releases/latest) · 个人维护

**本地运行 Inkling/Qwen 模型的推理运行时，RTX 30/40/50 适用**

面向 Linux/Windows 的本地模型运行时，启动 Inkling Low V3（1M token 上下文槽）或 Qwen3.8-27B Low（256K/262K 槽）本地服务器，通过脚本切换模型，在 127.0.0.1:8080/v1 暴露 OpenAI 兼容 API，按需加载视觉能力。提供 Very Low VRAM 模式（batch/microbatch 可调）、启动旗标（--port、--dry-run、--no-vision）与 RTX 3060/4070 Ti 实测速度表。要求 12 GB 以上显存、CUDA 13.3 兼容驱动、约 25 GB 磁盘；WSL2 仅在 RTX 5090 上测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容 API（127.0.0.1:8080/v1），支持模型 ID Inkling-2-Mini / L0xRE-27b-Low
- Inkling 支持 1,048,576-token 上下文槽，Qwen 支持 262,144-token
- Very Low VRAM 模式与 batch/microbatch 启动旗标，实测峰值节省 436 MiB
-  speculative decoding，v0.1.7.2 修复 RTX 30/40 卡上的解码崩溃

## 适用场景

- 在本地 RTX 显卡上运行大上下文模型并提供 API 服务
- 低显存桌面环境下以降批次方式运行模型
- 为 Agent/coding assistant 提供本地推理后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run Inkling Low V3 or Qwen3.8-27B Low locally on Linux or Windows. Inkling supports a 1M-token context slot, and Qwe
> L39: `start.cmd` and `start.sh` open the model selected during setup. The API is OpenAI-compatible at `http://127.0.0.1:

## 星数曲线

```mermaid
xychart-beta
    title "seanyourhighness/L0xRE-BeeLLama-Low 星数(近 15 点)"
    x-axis ["2026-10-25", "2026-11-08", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 0 --> 36
    line [3, 4, 18, 19, 21, 22, 23, 24, 25, 26, 27, 28, 31, 33, 33]
```

2026-10-25 3 → 2026-12-12 33（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `424603f0f054` · [字段定义](../../DATASET.md)*
