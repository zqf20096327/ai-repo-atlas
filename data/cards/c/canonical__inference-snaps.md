# canonical/inference-snaps

⭐ 58 · Go · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/canonical/inference-snaps) · [官网](https://documentation.ubuntu.com/inference-snaps) · 组织维护

**把本地 AI 推理模型打包成 snap 一键安装运行的工具集**

Canonical 推出的推理模型 snap 集合：将生成式模型与其依赖、调优后的运行时打包为 snap，用一条命令安装并在本地启动 API 端点。安装时按机器硬件（CPU/GPU/NPU）自动选择优化的运行时与权重，安装后完全离线运行，跨受支持的 Linux 发行版保证环境一致。当前提供 DeepSeek R1、Gemma、Qwen 系列、GLM、Nemotron、Phi 4、嵌入模型等约 20 余个模型 snap，安装前需先装加速驱动。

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

- 模型以 snap 形式一条命令安装并暴露本地 API 端点
- 按 CPU/GPU/NPU 硬件自动选择优化的运行时与权重
- 安装后完全离线运行，环境可复现且隔离
- 覆盖文本、视觉、思考、工具调用及文本嵌入等能力类型

## 适用场景

- 在本地机器上一键部署开源模型并提供 API
- 在无网络的设备上离线运行推理服务
- 在不同 Linux 发行版上获得一致的模型运行环境

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Inference Snaps turn complex generative model deployment into a single command.
> L27: - **Hardware-aware**: Automatically selects and deploys silicon-optimized runtime and model weights for your machin

## 星数曲线

```mermaid
xychart-beta
    title "canonical/inference-snaps 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-10", "2026-12-19", "2026-12-23"]
    y-axis "stars" 54 --> 59
    line [55, 56, 57, 58, 57, 58, 58]
```

2026-11-24 55 → 2026-12-23 58（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0fa290ececd5` · [字段定义](../../DATASET.md)*
