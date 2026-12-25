# Relic-Studios/ComfyUI-Universal-LoRA-Hub

⭐ 22 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/Relic-Studios/ComfyUI-Universal-LoRA-Hub) · 组织维护

**ComfyUI 多 LoRA 编排自定义节点：免接线堆叠与过滤**

一组 ComfyUI 自定义节点（共 5 个），提供 9 槽位多 LoRA 堆叠编排、内联链式过滤（声称无需改动现有工作流接线）、步数调度适配与 A/B 视觉对比及量化指标。通过 ComfyUI 原生 layer key 解析动态适配模型架构，声称开箱支持 README 列出的多个图像与视频扩散模型。安装方式包括 ComfyUI-Manager 一键安装、comfy-cli 或 git clone，需随 ComfyUI 运行，仓库另附基准复现脚本与测试套件。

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

- UniversalLoRAHub 9 槽位堆叠节点与 1-click .safetensors 导出
- UniversalLoRAFilter 内联过滤，声称零工作流改线
- 自动适配少步蒸馏与常规步数调度
- UniversalLoRAABCompare A/B 对比节点与 4× 热力图、量化指标

## 适用场景

- 在 ComfyUI 工作流中同时叠加多个 LoRA 而不重排节点连线
- 对多 LoRA 组合做 A/B 视觉与量化对比验证
- 适配少步蒸馏模型的步数调度

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: A standalone, **architecture-agnostic, 100% source-free** ComfyUI Multi-LoRA Stack Orchestrator, Zero-Rewire Inline 
> L81: ### Option 1: ComfyUI Registry / ComfyUI-Manager (1-Click Install — Live!)
> L97: Restart ComfyUI — find all 5 nodes under **`loaders/UniversalLoRAHub`** or import any workflow from `example_workfl

## 星数曲线

```mermaid
xychart-beta
    title "Relic-Studios/ComfyUI-Universal-LoRA-Hub 星数(近 8 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 11 --> 23
    line [12, 13, 16, 17, 20, 21, 22, 22]
```

2026-12-13 12 → 2026-12-25 22（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `93a38294a884` · [字段定义](../../DATASET.md)*
