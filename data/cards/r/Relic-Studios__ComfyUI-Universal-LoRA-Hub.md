# Relic-Studios/ComfyUI-Universal-LoRA-Hub

⭐ 20 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/Relic-Studios/ComfyUI-Universal-LoRA-Hub) · 个人维护

**ComfyUI 多 LoRA 堆叠编排节点，兼容图像/视频模型**

以 ComfyUI 自定义节点形式提供的 Multi-LoRA 编排工具，包含 5 个节点：9 槽位 LoRA 堆叠节点、零改线内联链过滤器、堆叠扩展总线、步数曲线覆写节点和 A/B 可视化对比节点。通过 ComfyUI 原生 layer key 解析机制动态适配模型架构，支持 Standard LoRA、LoCon、DoRA、LyCORIS 等适配器格式，并提供 .safetensors 导出与 CLI 基准测试脚本。安装途径包括 ComfyUI Manager、comfy-cli 与 git clone。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个节点：堆叠、零改线过滤器、扩展总线、调度覆写、A/B 对比
- 动态解析 layer key，兼容 ComfyUI 原生支持的图像/视频模型
- 支持 Standard LoRA/LoCon/DoRA/LyCORIS LoHa & LoKr/DWD 等适配器格式
- 提供 1-click .safetensors 导出与可复现 A/B 基准脚本

## 适用场景

- 在 ComfyUI 中同时叠加多张 LoRA 而不重新接线工作流
- 为少步蒸馏模型与标准步数模型自动适配采样调度
- 在 ComfyUI 内做 LoRA 组合的 A/B 视觉对比

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: A standalone, **architecture-agnostic, 100% source-free** ComfyUI Multi-LoRA Stack Orchestrator, Zero-Rewire Inline 
> L6: > Because `UniversalLoRAHub` and `UniversalLoRAFilter` resolve layer keys dynamically through ComfyUI's native `comf

## 星数曲线

```mermaid
xychart-beta
    title "Relic-Studios/ComfyUI-Universal-LoRA-Hub 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 11 --> 21
    line [12, 13, 16, 17, 20, 20]
```

2026-12-13 12 → 2026-12-19 20（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `20c5fde3144a` · [字段定义](../../DATASET.md)*
