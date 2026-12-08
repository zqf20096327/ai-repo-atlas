# Deno2026/comfyui-deno-custom-nodes

⭐ 247 · Python · GPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/Deno2026/comfyui-deno-custom-nodes) · [官网](https://github.com/Deno2026/comfyui-deno-custom-nodes#readme) · 个人维护

**为 ComfyUI 用户提供图像视频生产流程的节点集合**

一组 ComfyUI 自定义节点，覆盖输入准备、生成引导、结果对比、后期处理与画布组织五个环节。提供的节点包括多种图像加载器与尺寸控制、Ideogram Director 版式框图、LTX/Bernini 提示词与 LoRA 装载、音频转录参考流程、图像/视频对比滑块、RTX Video Super Resolution 上采样（需 Windows 与 NVIDIA RTX）、Film Grain 以及节点折叠等画布工具。通过 ComfyUI Manager 安装，另提供浏览器端视频对比、GIF/WebP 导出与 Discord 压缩工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五阶段节点组织：准备、生成、对比、收尾、整理
- RTX Video Super Resolution 节点依赖 NVIDIA VSR/nvvfx（Windows + RTX + nvidia-vfx 0.2+）
- Ideogram Director 以 bbox 版式生成 Ideogram 4 JSON 描述
- v0.7.129 起 Local LLM Loader 限定 Ollama 与 LM Studio 固定本地地址

## 适用场景

- 在 ComfyUI 工作流里加载多张参考图并统一尺寸
- 生成后用滑块对比图像或视频再决定是否保存
- 用 RTX 显卡对视频做超分辨率与去噪收尾
- 折叠大型工作流节点保持画布可读

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L9:  Practical ComfyUI nodes for the whole production loop.
> L17: > **v0.7.129** limits Local LLM Loader to Ollama and LM Studio at their fixed local addresses on the computer runni
> L29: 1. Open **ComfyUI Manager**, search for `Deno Custom Nodes`, and install the package.

## 星数曲线

```mermaid
xychart-beta
    title "Deno2026/comfyui-deno-custom-nodes 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 217 --> 248
    line [219, 222, 224, 225, 226, 227, 228, 229, 231, 234, 236, 237, 238, 239, 240, 241, 242, 244, 246, 246]
```

2026-11-08 219 → 2026-12-08 246（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9947115e6e03` · [字段定义](../../DATASET.md)*
