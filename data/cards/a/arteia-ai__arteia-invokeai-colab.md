# arteia-ai/arteia-invokeai-colab

⭐ 10 · Jupyter Notebook · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/arteia-ai/arteia-invokeai-colab) · 组织维护

**为无 GPU 用户提供在 Colab 上运行 Invoke AI 生图的 notebook**

该仓库提供一个 Google Colab notebook，用于在云端启动 Invoke AI v6.14.4 的完整 WebUI。流程为：打开 Colab 链接、按块准备环境、安装 Invoke AI 与 Cloudflared、启动界面后经 trycloudflare.com 公开 URL 访问；随后可在 Model Manager 中一键安装 SD、SDXL、SD 3.5、FLUX、LoRA、ControlNet 等模型。面向无本地 GPU、无技术背景、希望在浏览器中生成图像的用户。限制：依赖 Colab 环境（Free T4 约 4 分钟启动），许可证为 CC BY-NC 4.0，禁止商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Google Colab 上启动 Invoke AI v6.14.4 完整 WebUI，无需本地安装
- 通过 Cloudflare Tunnel 提供公开访问 URL
- 提供 Low VRAM 模式，支持 T4 GPU 的 Colab Free 环境
- Model Manager 一键安装 SD/SDXL/SD 3.5/FLUX/LoRA/ControlNet 模型

## 适用场景

- 我没有本地 GPU，想在浏览器里生成图像
- 想在 Colab 免费环境试用 Invoke AI 的完整界面
- 需要一键安装 SDXL、FLUX、ControlNet 等模型做图像生成与 inpainting

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L17: Usa Invoke AI en Google Colab con interfaz web completa. Sin instalación. Por ArteIA.
> L21: Una forma sencilla y bonita de usar **Invoke AI** directamente desde tu navegador —
> L24: Este notebook lanza la **WebUI completa de Invoke AI** desde Google Colab.

## 星数曲线

```mermaid
xychart-beta
    title "arteia-ai/arteia-invokeai-colab 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `42b1897b7f57` · [字段定义](../../DATASET.md)*
