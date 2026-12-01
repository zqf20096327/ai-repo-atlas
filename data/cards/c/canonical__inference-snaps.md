# canonical/inference-snaps

⭐ 58 · Go · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/canonical/inference-snaps) · [官网](https://documentation.ubuntu.com/inference-snaps) · 组织维护

**用 snap 一条命令在本地安装并运行 AI 模型推理**

Canonical 推出的本地模型推理分发方式：将模型权重与优化后的运行时打包为 snap，一条命令安装后在本机启动 API 端点。每个 snap 自带全部依赖，按设备 CPU/GPU/NPU 自动选择对应优化版本，安装后可完全离线运行，并保证在受支持的 Linux 发行版上环境一致。目前提供 Gemma、Qwen、DeepSeek、GLM、Nemotron、Phi 等约 20 个模型 snap，文档托管于 Ubuntu 文档站。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单条 snap install 命令安装模型与运行时
- 按 CPU/GPU/NPU 自动部署对应优化运行时与权重
- 安装后完全离线运行，本地暴露标准 API
- snap 保证跨 Linux 发行版环境一致与隔离

## 适用场景

- 在本地机器快速起一个模型 API 端点做实验
- 在无网络环境中运行本地推理
- 在 Linux 上避免手动配置推理依赖

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: > Install, run, and serve AI models as snaps — optimized for your hardware.
> L27: - **Hardware-aware**: Automatically selects and deploys silicon-optimized runtime and model weights for your machin
> L28: - **API-first design:** Exposes local standard APIs for integration.

## 星数曲线

```mermaid
xychart-beta
    title "canonical/inference-snaps 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-11-10", "2026-11-13", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 52 --> 59
    line [53, 54, 55, 56, 57, 58, 58]
```

2026-10-29 53 → 2026-12-01 58（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9efc72aa63f9` · [字段定义](../../DATASET.md)*
