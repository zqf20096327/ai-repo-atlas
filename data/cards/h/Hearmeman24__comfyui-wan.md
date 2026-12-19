# Hearmeman24/comfyui-wan

⭐ 59 · Python · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/Hearmeman24/comfyui-wan) · [官网](https://hearmemanai.com/runpod-templates/wan-2-2/) · 个人维护

**RunPod 模板：在 ComfyUI 中运行 Wan 2.1/2.2 视频生成**

HearmemanAI 发布的 RunPod 模板，部署后提供带 Wan 2.1/2.2 工作流的 ComfyUI 环境，覆盖文生视频、图生视频、文生图、SVI 视频延伸与 Wan Animate 角色动作迁移。通过部署前设置的环境变量下载标志选择安装哪些工作流与模型，可用 CivitAI token 拉取自有 LoRA/checkpoint。首次启动需 5-20 分钟下载模型，模板基于 CUDA 13.0 及以上版本构建；支持仅限作者 Discord 的 help-and-support 频道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 环境变量下载标志按需安装 Wan 2.1/2.2 工作流与模型
- 支持通过 civitai_token 拉取自有 CivitAI LoRA 与 checkpoints
- 内置 Wan Animate 动作/表情迁移与 SCAIL-2 角色动画工作流
- 每个工作流图内附带参数说明笔记

## 适用场景

- 在 RunPod 上一键部署 Wan 文生视频/图生视频环境
- 加载自己的 CivitAI LoRA 和 checkpoint 做视频生成
- 使用 Wan Animate 把动作表情迁移到角色视频

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: # Wan 2.1 and 2.2 video generation, ComfyUI on RunPod
> L15: Click Edit Template and open the environment variables tab. Set at least one download flag to
> L29: FYI: this template is built for CUDA 13.0 and above.

## 星数曲线

```mermaid
xychart-beta
    title "Hearmeman24/comfyui-wan 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 58 --> 60
    line [59, 59]
```

2026-12-18 59 → 2026-12-19 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5c2fabe7868c` · [字段定义](../../DATASET.md)*
