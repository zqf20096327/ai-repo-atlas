# Comfy-Org/ComfyUI

⭐ 154,127 · Python · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Comfy-Org/ComfyUI) · [官网](https://www.comfy.org/) · 组织维护

**节点图界面的扩散模型运行引擎，本地生成图像/视频/音频/3D**

以图/节点界面构建 AI 生成工作流的引擎与后端：无需写代码即可搭建图像、视频、音频、3D 与文本生成流程，支持加载 checkpoint、LoRA、ControlNet 等模型格式，工作流以 JSON 保存，生成的媒体文件可反向还原完整工作流。针对本地消费级硬件做异步权重流式与显存管理，可在 4GB 显存环境运行大型开源模型；核心可完全离线运行，通过 ComfyUI-Manager 扩展自定义节点，并提供桌面安装包、CLI、云端与企业版等多种形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 74,344 位贡献者
- 涨星:近 1 天 **+229**(自 20261016 起算)
- 安装:pypi 包 `comfy-cli` 月下载 78,726
- 平台:WINDOWS / MACOS / LINUX · 协议:—

## 能力要点

- 节点图构建图像/视频/音频/3D/文本生成工作流，无需代码
- 异步权重流式与显存管理，声称可在 4GB VRAM+8GB RAM 运行大型开源模型
- 生成的媒体文件可拖回画布还原完整工作流（含种子）
- 可通过 --offline 完全离线运行，支持自定义节点扩展

## 适用场景

- 本地用开源扩散模型生成和编辑图像与视频
- 把生成工作流部署为 API 端点接入生产流水线
- 在低显存消费级硬件上运行大型生成模型
- 通过 ComfyUI-Manager 安装社区自定义节点扩展功能

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L14: ComfyUI is the AI creation engine for visual professionals who demand control over every model, every parameter, an
> L17: - It is by far the most optimized inference engine for diffusion models in the world with a focus on local consumer
> L37: - Efficient local execution with asynchronous queueing, partial graph re-execution, smart VRAM and RAM management, 

## 星数曲线

```mermaid
xychart-beta
    title "Comfy-Org/ComfyUI 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 149150 --> 154579
    line [149602, 149793, 149944, 150093, 150240, 150403, 150694, 150844, 150961, 151096, 151222, 151399, 151530, 151756, 151919, 152048, 152191, 152351, 152543, 152698, 152878, 153033, 153162, 153410, 153794, 153973, 154127]
```

2026-12-03 149,602 → 2027-01-01 154,127（+4,525）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `eea442e3d810` · [字段定义](../../DATASET.md)*
