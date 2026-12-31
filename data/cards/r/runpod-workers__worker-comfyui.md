# runpod-workers/worker-comfyui

⭐ 754 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/runpod-workers/worker-comfyui) · 组织维护

**为开发者把 ComfyUI 工作流部署为 Runpod 无服务器 API 的 Docker worker**

该项目提供一组 Docker 镜像，将 ComfyUI 以 Runpod serverless worker 形式运行：用户通过 /run、/runsync、/health 端点提交 ComfyUI 导出的工作流 JSON，返回 base64 图片或 S3 URL。镜像分为无模型的基础版与预置 FLUX.1、SDXL、SD3 模型的版本；支持环境变量配置 S3 上传、SSH 访问、按请求传入 Comfy.org API key。部署依赖 Runpod 平台账号与 endpoint，请求体有 10MB/20MB 尺寸限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供预置 FLUX.1/SDXL/SD3 模型与无模型基础版的多档 Docker 镜像
- 暴露 /run（异步轮询）与 /runsync（同步等待）两种端点，支持 webhook 回调
- 支持将生成图片上传至 S3 并返回 URL，未配置时默认返回 base64
- 支持通过 PUBLIC_KEY 环境变量开启 SSH 访问 worker

## 适用场景

- 把 ComfyUI 工作流作为 API 接入自己的应用后端
- 在 Runpod 上按需弹性生成图片而无需常驻 GPU 实例
- 向团队提供统一的图像生成 endpoint

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: This project allows you to run ComfyUI workflows as a serverless API endpoint on the Runpod platform. Submit workflo
> L13: 1. 🐳 Choose one of the available Docker images for your serverless endpoint (e.g., `runpod/worker-comfyui:<version>

## 星数曲线

```mermaid
xychart-beta
    title "runpod-workers/worker-comfyui 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 748 --> 755
    line [750, 749, 750, 751, 752, 753, 754, 754]
```

2026-12-02 750 → 2026-12-31 754（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `4521f6a8742f` · [字段定义](../../DATASET.md)*
