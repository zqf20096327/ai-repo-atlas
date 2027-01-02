# SOLRICKS/comfyui-solricks

⭐ 26 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/SOLRICKS/comfyui-solricks) · [官网](https://solricks.com/en) · 组织维护

**面向 ComfyUI 用户的开源视频制作与性能优化节点合集**

为 ComfyUI 提供一组自定义节点与配套工具，覆盖 AI 视频生产、后期处理和性能优化：含 GPU Optimizer（模型感知的推理优化与 VRAM 管理）、GB10-Attn、MiniMax H3 潜空间视频放大、电影感调色特效、GPU 加速的 SDR/HDR10 增强，以及基于 CPU 的多语言提示词过滤节点。另附带独立 Web 界面（Node.js 20+，npm run dev 启动），支持工作流发现、模型与 LoRA 选择和批量生成。通过 ComfyUI Manager 搜索安装或克隆至 custom_nodes 目录。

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

- GPU Optimizer 节点提供模型感知的推理优化与 VRAM 管理
- GB10-Attn 节点面向兼容的 NVIDIA GB10 系统提供 Sol-Attn 集成
- TrueHDR 节点提供 GPU 加速的 SDR 与 HDR10 视频增强
- 附带独立 Web 界面，支持工作流发现与批量生成

## 适用场景

- 在 ComfyUI 中进行 AI 视频生成与后期处理
- 优化本地 GPU 显存与推理性能
- 为视频添加 HDR10/电影感调色效果
- 过滤生成前的多语言提示词内容

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L13: A collection of ComfyUI nodes for AI video production, post-processing, and performance optimization.
> L17: A standalone web interface for local ComfyUI, with workflow discovery, dynamic model and LoRA selection, and batch 

## 星数曲线

```mermaid
xychart-beta
    title "SOLRICKS/comfyui-solricks 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-14", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 27
    line [14, 15, 16, 24, 26, 26]
```

2026-12-03 14 → 2027-01-02 26（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ac3ba05528dd` · [字段定义](../../DATASET.md)*
