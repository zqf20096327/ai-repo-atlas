# 0xWhiteMage/local-ai-system-optimiser

⭐ 81 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/0xWhiteMage/local-ai-system-optimiser) · [官网](https://kearugalabs.com) · 个人维护

**为本地 AI 主机的操作系统与硬件做可回滚调优的 CLI 工具**

面向在自有机器上运行本地推理的用户，检测硬件（DGX Spark/GB10、RTX 20-50、Apple Silicon、AMD/Linux）后仅提供与该机型相关的系统级调优项：内存上限、电源模式、功耗/时钟限制、持久化模式等。每次改动先 dry-run 预览并记录原始值，支持 --rollback-unproven 按用户实测 tokens/s 自动回滚未带来提升的目标。工具本身不接触推理引擎，仅调整其下层的 OS 与硬件，使用 Python 标准库实现，MIT 许可。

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

- 改动前记录原值、可回滚，未证明有效的调优按阈值自动还原
- 基准工作流记录每项调优的 tokens/s、内存带宽、温度、功耗增量
- 检测当前在默认端口服务的推理引擎并构造基准命令
- 支持通过 SSH 管理多台主机

## 适用场景

- 在 DGX Spark、RTX 工作站或 Apple Silicon 上提升本地推理吞吐
- 通过实测判断每项系统调优是否值得保留
- 用一台终端批量管理多台本地 AI 主机的系统配置

## 场景标签

 · 领域:系统工具/本地 AI 基础设施

## 证据(README 行号)

> L5:  One guided command finds what your DGX Spark, RTX box, Apple Silicon Mac, or AMD/Linux machine is leaving on the ta
> L62: - 🧰 **Engine-agnostic** — works with llama.cpp, Ollama, vLLM, MLX, or anything that prints tokens/s; the optimiser 

## 星数曲线

```mermaid
xychart-beta
    title "0xWhiteMage/local-ai-system-optimiser 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-24", "2026-12-28", "2027-01-02"]
    y-axis "stars" 75 --> 81
    line [76, 77, 79, 80, 80]
```

2026-12-20 76 → 2027-01-02 80（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `74059640c3d6` · [字段定义](../../DATASET.md)*
