# jefoce/unplatform-ai-provider-node

⭐ 5 · Python · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/jefoce/unplatform-ai-provider-node) · [官网](unplatform.app) · 个人维护

**将 ComfyUI 工作流接入 Unplatform AI 应用的节点包**

一个 ComfyUI 自定义节点包（UPAI），把保存的 ComfyUI 工作流注册为 Unplatform AI 应用中的"模型"：应用通过一个 URL 连接本地 ComfyUI 端点，用户在自己的 GPU 上生成图像与视频。内置 11 个工作流，覆盖 9 个图像/视频模型（FLUX.2 Klein、LTX 2.5、MiniMax H3、Qwen 2.1、Wan 2.2 等）并列出各自的 VRAM 要求与生成模式（T2I/I2I/T2V/I2V/FLF2V 等）；另含 SeedVR2、BiRefNet HR、FILM 等核心工具工作流。安装走 ComfyUI Manager，需应用 0.6.0 支持 UPAI Mask。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个工作流将 9 个图像/视频模型封装为应用内可用模型
- 各工作流标注生成模式与 VRAM 要求（12–32 GB）
- 含 SeedVR2 升采样、BiRefNet 去背景、FILM 插帧等核心工具工作流
- 小显存显卡可 offload 到系统 RAM 运行，速度较慢

## 适用场景

- 在自己的 GPU 上通过 Unplatform AI 应用生成本地 ComfyUI 工作流的图像
- 将文生视频、图生视频、首尾帧视频等工作流接入应用调用
- 用统一界面调用升采样、去背景、插帧等后期工具

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L4: > Turn any ComfyUI workflow into a model for Unplatform AI. Save it, add one URL in the app, generate.
> L6: Unplatform AI connects through the UPAI node pack to a local ComfyUI endpoint, shown in the app
> L107: 11 workflows. Some workflows hold several models. A required UPAI Mask needs app 0.6.0.

## 星数曲线

```mermaid
xychart-beta
    title "jefoce/unplatform-ai-provider-node 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 6
    line [3, 5]
```

2026-12-20 3 → 2026-12-21 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e586b90b640b` · [字段定义](../../DATASET.md)*
