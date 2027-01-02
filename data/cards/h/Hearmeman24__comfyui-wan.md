# Hearmeman24/comfyui-wan

⭐ 61 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/Hearmeman24/comfyui-wan) · [官网](https://hearmemanai.com/runpod-templates/wan-2-2/) · 个人维护

**在 RunPod 上部署 ComfyUI 运行 Wan 2.2/2.1 视频生成的模板**

由 HearmemanAI 发布的 RunPod 模板，在云端 Pod 中部署 ComfyUI 并按需下载 Wan 2.1/2.2 的文生视频、图生视频、文生图、SVI 视频延伸与 Wan Animate、SCAIL-2 工作流及配套模型。部署前通过环境变量设置下载标志，未设置时启动空 ComfyUI；支持 civitai_token 拉取自有 LoRA/检查点，模板构建于 CUDA 13.0 及以上。启动后经端口 8188 使用 ComfyUI，8888 使用 JupyterLab，支持通过 Discord 获取支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 环境变量下载标志按需预装 Wan 2.1/2.2 模型与工作流
- 支持 civitai_token 与 ID 变量下载自有 LoRA/检查点
- 工作流图内嵌说明注释，标注关键设置
- 共享模型在多个下载标志间只下载一次

## 适用场景

- 在 RunPod 上快速启动 Wan 视频生成环境
- 对图片做动画化或延伸已有视频
- 将动作与表情迁移到角色（Wan Animate/SCAIL-2）
- 在 Pod 上加载自己的 CivitAI LoRA 与检查点

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3:  Wan 2.2 ComfyUI Runpod template: animate images and extend videos
> L21: Click Edit Template and open the environment variables tab. Set at least one download flag to
> L35: FYI: this template is built for CUDA 13.0 and above.

## 星数曲线

```mermaid
xychart-beta
    title "Hearmeman24/comfyui-wan 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 58 --> 62
    line [59, 60, 61, 61]
```

2026-12-18 59 → 2027-01-02 61（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e01637b80bad` · [字段定义](../../DATASET.md)*
