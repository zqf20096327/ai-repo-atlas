# spk-c/ninfer-all-rtx4090

⭐ 78 · C++ · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/spk-c/ninfer-all-rtx4090) · [官网](https://spk-c.github.io/ninfer-all-rtx4090/) · 个人维护

**在 RTX 4090 24GB 上原生推理 Qwen4-35B-A3B 的引擎**

NInfer-all 的独立维护分支，为 RTX 4090（SM89）提供 Qwen4-35B-A3B 的 C++/CUDA 原生推理：Heretic V2 量化制品（IQ3_S/IQ4_XS）、MTP 与 DFlash2 投机解码、视觉权重 overlay、INT8 KV cache、204,800 位置上下文，并通过 OpenAI 兼容 API 暴露 localhost 服务。支持 Windows/Linux，提供 npm/PyPI/Docker/Scoop 等安装途径，无需本地编译。附 RTX 4090 基准数据、内置监控面板，支持 Qwen3.5-4、Gemma 4、DeepSeek-V4.1-Flash 等模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RTX 4090 24GB 原生 SM89 构建，附可复现基准与数值校验
- MTP 与 DFlash2 投机解码、INT8 KV、视觉 overlay、长上下文服务
- OpenAI 兼容本地 API 与只读监控面板（/monitor）
- npm/PyPI/Docker/Scoop/Chocolatey/WinGet 多渠道安装，免本地编译

## 适用场景

- 在单张 RTX 4090 上本地服务 Qwen4-35B-A3B
- 通过 OpenAI 兼容 API 接入本地长上下文推理
- 查看本地服务的 token 速率与 KV 占用遥测

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Native C++/CUDA inference for **Qwen4-35B-A3B on NVIDIA RTX 4090 (24 GB)**.
> L5: long-context serving and an OpenAI-compatible local API. An independently maintained
> L47: ## Install with your package manager

## 星数曲线

```mermaid
xychart-beta
    title "spk-c/ninfer-all-rtx4090 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 85
    line [3, 4, 5, 6, 7, 8, 10, 11, 13, 78, 78]
```

2026-11-27 3 → 2026-12-08 78（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7ecbba7b1ec0` · [字段定义](../../DATASET.md)*
