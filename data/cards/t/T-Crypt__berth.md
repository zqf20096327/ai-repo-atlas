# T-Crypt/berth

⭐ 311 · Go · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/T-Crypt/berth) · [官网](https://t-crypt.github.io/berth/) · 个人维护

**单机 GPU 资源排队管理器：让 AI 引擎与游戏轮流用卡**

用 Go 编写的单机 GPU 资源管理器：程序通过 lease（租约）获得显卡使用权，berthd 守护进程按 hold/foreground/interactive/batch 优先级排队，在 GPU 驱动报告显存释放后才授予下一租约。支持识别并读取 llama.cpp、Ollama、vLLM、ComfyUI 等引擎的默认端口，提供 OpenAI 兼容网关（preview）、模型下载校验、RAM 驻留加速切换、Prometheus 指标与本地 Web UI。范围限定一台工作站 1-8 张卡，非集群调度器；当前状态为 alpha。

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

- 按优先级排队并在驱动确认显存空闲后授予租约，避免 OOM 崩溃
- 自动识别 llama.cpp/Ollama/vLLM/SGLang/ComfyUI 等引擎默认端口
- OpenAI 兼容网关按需拉起引擎并流式返回（/v1/chat/completions 等路由）
- 引擎可驻留 RAM/cuda-checkpoint 加速切换，报告占用显存的无租约进程

## 适用场景

- 模型服务、ComfyUI 出图和游戏共用一张消费级 GPU 时排队调度
- 本地 LLM 工作站上切换模型降低重载等待
- 给 Claude Code 等 agent 提供租用显卡的技能接口

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: Berth makes your GPU programs take turns. A model server, a ComfyUI workflow, a game and a
> L88: - Berth reads llama.cpp, llama-swap, Ollama, vLLM, SGLang, ComfyUI, Kokoro, LM Studio, KoboldCpp, TabbyAPI and Loca
> L103: - `berth gateway` puts every engine behind one OpenAI-compatible port. Name a model and Berth starts its engine, w

## 星数曲线

```mermaid
xychart-beta
    title "T-Crypt/berth 星数(近 15 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 295 --> 312
    line [296, 297, 298, 299, 300, 301, 302, 303, 304, 305, 306, 308, 310, 311, 311]
```

2026-11-14 296 → 2026-12-13 311（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `04b8295d5b03` · [字段定义](../../DATASET.md)*
