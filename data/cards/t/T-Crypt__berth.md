# T-Crypt/berth

⭐ 323 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/T-Crypt/berth) · [官网](https://t-crypt.github.io/berth/) · 个人维护

**给单机 GPU 程序排队的租约管理器，避免显存冲突**

用 Go 编写的单机 GPU 资源管理器，通过租约（lease）机制让模型服务、ComfyUI 工作流、游戏、渲染等程序轮流使用显卡：请求按 hold/foreground/interactive/batch 优先级入队，排空当前占用者并等 GPU 驱动报告显存空闲后才授予下一租约。单二进制部署，读取 llama.cpp、Ollama、vLLM 等引擎默认端口，提供 OpenAI 兼容网关、RAM 停车加速切换、模型下载校验、Web UI 与 Prometheus 指标。Linux+NVIDIA 为支持路径，AMD/Windows/多卡为实验性；定位单机 1-8 卡，非集群调度器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 GPU 驱动显存读数的租约排队与优先级排空机制
- OpenAI 兼容网关按需拉起引擎（/v1/chat/completions 等路由）
- 引擎 RAM 停车与 cuda-checkpoint 加速模型切换
- 自动检测 Steam/Lutris 等游戏并让 AI 引擎让卡

## 适用场景

- 单机上让模型服务、ComfyUI 和游戏共用一张卡不爆显存
- 本地多引擎切换时缩短模型加载等待
- 给 agent/脚本提供预约与租用 GPU 的接口
- 排查占着显存不释放的进程

## 场景标签

`图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L13: Berth makes your GPU programs take turns. A model server, a ComfyUI workflow, a game and a
> L89: - Berth reads llama.cpp, llama-swap, Ollama, vLLM, SGLang, ComfyUI, Kokoro, LM Studio, KoboldCpp, TabbyAPI and Loca
> L104: - `berth gateway` puts every engine behind one OpenAI-compatible port. Name a model and Berth starts its engine, w

## 星数曲线

```mermaid
xychart-beta
    title "T-Crypt/berth 星数(近 20 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 301 --> 325
    line [303, 304, 305, 306, 308, 310, 311, 310, 312, 313, 314, 315, 316, 317, 318, 320, 321, 322, 323, 323]
```

2026-11-30 303 → 2026-12-29 323（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `76cea4b721a5` · [字段定义](../../DATASET.md)*
