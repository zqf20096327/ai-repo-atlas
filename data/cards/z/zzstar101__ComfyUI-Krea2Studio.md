# zzstar101/ComfyUI-Krea2Studio

⭐ 3 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/zzstar101/ComfyUI-Krea2Studio) · 个人维护 · 中文 README

**面向 ComfyUI 用户的 Krea 2 图像生成节点包与工作流套件**

一个 ComfyUI 自定义节点包与工作流合集，围绕 Krea 2 Turbo 与 MOSS-Image 模型构建：提供 13 个 Krea 2 多 LoRA 预设、MOSS 柔光预设、针对 Qwen3-VL 文本编码器的 4 物理锚点提示词构建器，以及 1K→2K→4K 分辨率提升管线和 MOSS→Krea 2 跨模型接力工作流。内置按 LoRA 精确下载的模型下载器（支持 int8/fp8/nvfp4/bf16 精度与国内镜像），并附带可被 Claude Code 等 Agent 通过 CLI 调用的生成脚本。目标用户是使用 16GB 内存/12GB 显存级别设备的 ComfyUI 用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个轻量自定义节点，无额外 pip 依赖
- 13 个多 LoRA 预设与 4 物理锚点提示词构建器
- 16GB RAM 安全的 1K→2K→4K 与 MOSS→Krea 2 跨模型接力工作流
- 带预设模型下载器（断点续传、safetensors 校验、全球/中国镜像）与 Agent 可调用的 CLI

## 适用场景

- 在 12GB 显存的本地 GPU 上用 ComfyUI 生成动漫/写实混合风格图像
- 通过 MOSS 先行生成含清晰中英文文字的海报版式，再交给 Krea 2 做风格精修
- 用 Claude Code 等 Agent 编写提示词并触发本地渲染
- 按所选预设只下载对应的 LoRA 权重

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: A lightweight **ComfyUI custom node pack & full workflow suite** engineered for **Krea 2 Turbo & MOSS-Image** — feat
> L54: * **Agent-First CLI & Skill (`scripts/krea2_gen.py` + `skills/krea2-studio/SKILL.md`)**
> L105: ## Use with AI Agents (CLI + Skill)

## 星数曲线

```mermaid
xychart-beta
    title "zzstar101/ComfyUI-Krea2Studio 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `671e6615a763` · [字段定义](../../DATASET.md)*
