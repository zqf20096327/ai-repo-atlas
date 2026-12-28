# lonecatone23/ComfyUI_LC123_nodes

⭐ 85 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lonecatone23/ComfyUI_LC123_nodes) · 个人维护

**ComfyUI 工作流的 164 节点工具包：优化、采样与提示构建**

面向 ComfyUI 的自定义节点合集，含 164 个 Python 节点与 7 个 JS-only 节点。覆盖画布工具（对齐、连线特效、优化报告）、LC Model Optimizer（按机器加载合适文件与加速项）、LoRA 加载器、光照与肤色处理、提示构建、区域注意力和 CivitAI 元数据保存等。性能设置为 UI 层面，不改变生成结果；安装方式在 README 的 Install 章节说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 164 个 Python 节点 + 7 个 JS-only 节点，含 NODES.md 全节点目录
- Comfy Optimization Report 与 System & Model Optimization Report 生成可下载 CSV
- LC Model Optimizer 依据机器报告自动加载合适文件与加速项（Sage/Triton/fp8 等）
- 支持 Flux、Krea 2、Wan 2.2、SDXL 等多系列模型文件推荐

## 适用场景

- 低显存环境下优化 ComfyUI 工作流的运行速度
- 为工作流整理提示词与区域提示
- 为本地硬件挑选合适的模型文件与量化版本

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Custom nodes for ComfyUI by lonecatone23.
> L9: - **Version:** 1.58.28 · **164 Python nodes** · **7 JS-only** (LC Bypasser, LC Mute, LC Groups Bypasser, LC Easy Gro
> L21: 4. LC Model Optimizer (loads the right files and speed-ups for your machine)

## 星数曲线

```mermaid
xychart-beta
    title "lonecatone23/ComfyUI_LC123_nodes 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 84 --> 86
    line [85, 85]
```

2026-12-26 85 → 2026-12-28 85（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c175ba6b36ab` · [字段定义](../../DATASET.md)*
