# SuperDistance/basalt-rtx-spark

⭐ 9 · C++ · MIT · 推送 2026-12-18 · [GitHub](https://github.com/SuperDistance/basalt-rtx-spark) · 个人维护

**在 RTX Spark N1X 笔记本上本地运行 Qwen 大模型的推理引擎**

面向 Windows on Arm（sm_121）的本地 LLM 推理引擎，在 NVIDIA RTX Spark N1X 笔记本上运行 Qwen3.8-Flash-Next（约 120B MoE）。机制包括多 token 预测投机解码、分块预填充（新提示边读边解码）、专家跨统一内存布置与 W4A16 内核。提供 OpenAI/Anthropic 兼容 API 与 Web UI。以 Windows Arm64 ZIP 发行，运行 setup.cmd 与 start.cmd 启动；需 128GB 内存的 N1X 设备、约 120GB 磁盘与 ARM64 VC++ 运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 兼容端点，支持图像输入
- MoE 专家跨 GPU 显存与固定 RAM 统一布置
- MTP 投机解码与分块预填充调度
- 提供多种量化档位（UD-IQ3_XXS 默认、NVFP4 等）

## 适用场景

- 在 RTX Spark N1X 笔记本上离线运行大模型聊天服务
- 为本地聊天应用与编码 agent 提供 OpenAI 兼容 API
- 在同一台设备上并发服务多个本地推理请求

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L32: - **A native Windows app.** No Linux, WSL or Docker: unzip, run `setup.cmd`, run `start.cmd`.
> L37: - **Drop-in API.** OpenAI- and Anthropic-compatible endpoints, so chat apps and coding agents connect unchanged.
> L49: 3. Run `start.cmd`, then open `http://127.0.0.1:8080/` for the web UI, or point any OpenAI client at

## 星数曲线

```mermaid
xychart-beta
    title "SuperDistance/basalt-rtx-spark 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 10
    line [3, 4, 5, 6, 7, 8, 9, 9]
```

2026-12-09 3 → 2026-12-26 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6a01fe30c6e2` · [字段定义](../../DATASET.md)*
