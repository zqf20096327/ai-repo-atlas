# T-Crypt/berth

⭐ 317 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/T-Crypt/berth) · [官网](https://t-crypt.github.io/berth/) · 个人维护

**给本机 GPU 程序排队的资源管理器，避免显存冲突**

用 Go 编写的单机 GPU 资源管理器：以租约（lease）机制控制模型服务、ComfyUI、游戏、渲染等程序轮流使用显卡，仅当驱动报告显存空闲时授予下一租约。按 hold/foreground/interactive/batch 四级优先级排队，支持排水切换、RAM 驻留、抢占检测（stowaway）与模型下载校验。面向拥有 1-8 块 GPU 的工作站或小型服务器用户；Linux + NVIDIA 为受支持路径，AMD/Windows/多卡为实验性，非集群调度器。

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

- 按驱动显存读数授予租约，程序轮流使用单卡
- 优先级队列与安全排水（drain），避免 OOM 崩溃
- 自动识别 llama.cpp、Ollama、vLLM、SGLang、ComfyUI 等引擎默认端口
- OpenAI 兼容网关（preview）与 Agent 租卡技能集成

## 适用场景

- 本地同时跑 LLM 服务、ComfyUI 和游戏时排解显存冲突
- 游戏/渲染前临时让 AI 引擎让出显卡
- 给多台引擎按日程预约 GPU 使用时段

## 场景标签

 · 领域:系统工具/GPU 基础设施

## 证据(README 行号)

> L13: Berth makes your GPU programs take turns. A model server, a ComfyUI workflow, a game and a
> L89: - Berth reads llama.cpp, llama-swap, Ollama, vLLM, SGLang, ComfyUI, Kokoro, LM Studio, KoboldCpp, TabbyAPI and Loca
> L104: - `berth gateway` puts every engine behind one OpenAI-compatible port. Name a model and Berth starts its engine, w

## 星数曲线

```mermaid
xychart-beta
    title "T-Crypt/berth 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 300 --> 318
    line [301, 302, 303, 304, 305, 306, 308, 310, 311, 310, 312, 313, 314, 315, 316, 317, 317]
```

2026-11-24 301 → 2026-12-23 317（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1f6854989403` · [字段定义](../../DATASET.md)*
