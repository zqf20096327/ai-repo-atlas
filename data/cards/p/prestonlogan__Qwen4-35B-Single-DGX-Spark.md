# prestonlogan/Qwen4-35B-Single-DGX-Spark

⭐ 40 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/prestonlogan/Qwen4-35B-Single-DGX-Spark) · 个人维护

**在单台 NVIDIA DGX Spark 上部署 Qwen4-35B-A3B 推理服务的配置配方**

提供在单台 NVIDIA DGX Spark（GB10，128 GB 统一内存）上以 vLLM 运行 RadixArk/Qwen4-35B-A3B-NVFP4 模型并以 OpenAI 兼容 API 暴露的部署配方。含两种模式：默认 standard 模式使用 vLLM，可选 fast 模式使用 Hibana 引擎（3-bit 专家权重）。README 记录了吞吐量基准、质量测试、投机解码与在线权重量化等配置项，通过 docker-compose 启动，支持思考开关、工具调用、SSE 流式与图像输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- standard（vLLM）与 fast（Hibana 引擎、3-bit 专家）两种模式，同一 OpenAI 兼容 API
- 加载时在线权重量化，无需落盘派生 checkpoint
- 内置 DFlash2 草稿模型的投机解码配置与 MoE 后端等 .env 配置项
- 附带 bench/ 基准脚本与 tools/check.py 能力自检

## 适用场景

- 在手头有一台 DGX Spark 时本地搭建多模态 LLM API 服务
- 复现 README 中的吞吐与质量基准数据
- 通过配置切换 vLLM 与 Hibana 两种推理引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: DGX Spark (GB10, Grace Blackwell, 128 GB unified memory)** with vLLM, exposed as
> L14: Two modes: **standard** (vLLM, the default) and opt-in **fast mode** (Hibana engine, 3-bit experts, up to 6x v1.0.0

## 星数曲线

```mermaid
xychart-beta
    title "prestonlogan/Qwen4-35B-Single-DGX-Spark 星数(近 15 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1 --> 43
    line [4, 14, 17, 19, 23, 28, 29, 32, 35, 36, 37, 38, 39, 40, 40]
```

2026-12-05 4 → 2026-12-31 40（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d776a2fd70a6` · [字段定义](../../DATASET.md)*
