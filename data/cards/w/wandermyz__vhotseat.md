# wandermyz/vhotseat

⭐ 18 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/wandermyz/vhotseat) · 个人维护

**让本地 LLM 与 ComfyUI 在同一 GPU 上轮流使用的调度器**

vhotseat 通过门控机制协调多个 GPU 工作负载共享一块显卡：LLM 服务器在加载前调用 pre-load hook，ComfyUI 通过自定义节点在任务前等待并卸载对方，准入检查确保加载前有足够 VRAM 与 RAM，且不打断正在运行的推理或渲染。除内置 Strata 与 ComfyUI 示例外，任何 GPU 工作负载可通过配置、hook、插件或代理接入。通过 uv/pipx 安装，提供 doctor/status/web 等 CLI 与仪表盘，支持 Linux 与实验性 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU 门控调度：工作负载轮流使用 VRAM 与 RAM，不打断运行中的任务
- 覆盖任意客户端（agent、脚本、web UI、curl），无需修改服务器
- 除 LLM 外可接入任意 GPU 工作负载（TTS、训练等），通过配置或驱动扩展
- 提供 doctor/status/web 仪表盘，展示 RAM/VRAM 时间线与交接事件

## 适用场景

- 在一块消费级显卡上让本地 LLM agent 驱动 ComfyUI 渲染而不 OOM
- 多轮渲染→审查→渲染的无人值守长时工作流
- 协调多个 GPU 服务器（LLM、TTS、训练任务）按序使用显存

## 场景标签

 · 领域:AI 基础设施/资源调度

## 证据(README 行号)

> L51: through a **gate** right before it loads, and vhotseat makes room by releasing
> L63: Strata and ComfyUI are just the built-in examples: anything that uses the GPU
> L76: uv tool install vhotseat      # or: pipx install vhotseat

## 星数曲线

```mermaid
xychart-beta
    title "wandermyz/vhotseat 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-26", "2026-12-27"]
    y-axis "stars" 12 --> 19
    line [13, 14, 15, 16, 17, 18, 18]
```

2026-11-28 13 → 2026-12-27 18（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `25105ca33640` · [字段定义](../../DATASET.md)*
