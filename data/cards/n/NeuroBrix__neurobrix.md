# NeuroBrix/neurobrix

⭐ 70 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/NeuroBrix/neurobrix) · [官网](https://neurobrix.org) · 个人维护

**单引擎本地运行语言/语音/图像/视频模型的推理引擎**

以 `.nbx` 容器格式打包模型计算图、权重与运行时默认值，通过通用执行流程（自回归解码、迭代去噪、编码器-解码器等）在同一引擎上运行语言、语音、图像与视频模型，hub 提供 54 个模型。提供 Triton 与 PyTorch 两条独立计算分支；依据机器硬件配置文件计算组件放置方案（单 GPU/多 GPU/流式/主机内存卸载），放不下时拒绝请求并给出数据。通过 pip 安装，`neurobrix serve/chat/run` 提供常驻服务、多轮对话与单次运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一种 `.nbx` 容器格式承载计算图、权重与运行时配置
- Triton（无需 PyTorch）与 PyTorch 双计算分支运行同一容器
- 基于硬件配置自动计算放置方案，`--explain-plan` 打印计划
- 支持 NVIDIA/AMD/Intel/Apple GPU 与 CPU，覆盖 Linux/Windows/macOS

## 适用场景

- 在自有 GPU 上本地运行 LLM、TTS、语音识别与扩散模型
- 无 PyTorch 环境下用 Triton 引擎执行推理
- 通过 serve/chat 提供常驻模型服务与多轮对话

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L65: - **One engine and one container format for every family it runs.** A model is shipped as
> L72: - **Two independent compute branches over the same container.** The default branch runs
> L90: NeuroBrix requires Python 3.10 or newer. See the

## 星数曲线

```mermaid
xychart-beta
    title "NeuroBrix/neurobrix 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-26", "2026-12-27"]
    y-axis "stars" 69 --> 74
    line [72, 73, 72, 73, 72, 71, 72, 73, 72, 71, 70, 70]
```

2026-11-28 72 → 2026-12-27 70（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e12e38d96e0d` · [字段定义](../../DATASET.md)*
