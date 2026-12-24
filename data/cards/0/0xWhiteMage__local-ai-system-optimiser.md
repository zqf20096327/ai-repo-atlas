# 0xWhiteMage/local-ai-system-optimiser

⭐ 79 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/0xWhiteMage/local-ai-system-optimiser) · [官网](https://kearugalabs.com) · 个人维护

**为本地 AI 机器提供可撤销的操作系统与硬件调优工具**

面向运行本地推理的机器（NVIDIA DGX Spark/GB10、RTX Linux、AMD、Apple Silicon）的系统调优 CLI/TUI 工具：先检测硬件与正在运行的推理引擎，仅应用与该平台相关的可逆设置，对每项变更记录前后基准（tokens/s、内存带宽、温度、功耗），并支持 dry-run 预览与逐项回滚。支持通过 SSH 管理多台主机，实验性改动默认关闭，未通过阈值验证的变更可自动回退。以 Python 标准库实现，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐项变更的前后实测与 delta 记录（tokens/s、带宽、温度、功耗）
- 变更全部可逆：dry-run 预览、逐项记录原值、reset 回滚
- 自动检测硬件平台与正在服务的推理引擎（Ollama/llama.cpp/vLLM/LM Studio 等默认端口）
- SSH 面向多主机/集群，各主机按自身检测结果适配

## 适用场景

- 为本地运行 LLM 的工作站做可撤销的系统级调优
- 用自己的推理工作负载验证每项调优是否有效
- 通过 SSH 批量调优多台推理主机

## 场景标签

 · 领域:本地 AI 基础设施/系统调优

## 证据(README 行号)

> L5:  One guided command finds what your DGX Spark, RTX box, Apple Silicon Mac, or AMD/Linux machine is leaving on the ta
> L62: - 🧰 **Engine-agnostic** — works with llama.cpp, Ollama, vLLM, MLX, or anything that prints tokens/s; the optimiser 
> L67: - 🧭 **Detects your harness for you** — press `B` in the guided interface and it detects inference engines **serving

## 星数曲线

```mermaid
xychart-beta
    title "0xWhiteMage/local-ai-system-optimiser 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 75 --> 80
    line [76, 77, 79]
```

2026-12-20 76 → 2026-12-24 79（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `41d4e23187f4` · [字段定义](../../DATASET.md)*
