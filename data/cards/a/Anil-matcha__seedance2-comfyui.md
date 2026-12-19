# Anil-matcha/seedance2-comfyui

⭐ 50 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Anil-matcha/seedance2-comfyui) · [官网](https://muapi.ai/playground/seedance-2.0-mini-image-to-video) · 个人维护

**在 ComfyUI 内通过 MuAPI 生成字节跳动 Seedance 视频的节点包**

一组 ComfyUI 自定义节点与示例工作流，通过 muapi.ai API 调用字节跳动 Seedance 2.0 / 2 Mini 视频生成模型。提供文本生成视频、参考图生成视频（最多 9 张图）、多模态 Omni Reference（图/视频/音频引用）、一致性角色表与角色视频、视频续写、视频下载保存等节点。安装依赖 ComfyUI 环境，需注册 muapi.ai 获取 API key；本仓库面向 Seedance 2.0/2 Mini，2.5 由配套仓库提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个 ComfyUI 节点：T2V、I2V、Omni Reference、角色一致性、Extend、Save Video 等
- Omni Reference 支持图像、视频片段与音频作为多模态参考输入
- Consistent Character 从 1–3 张照片生成 4K 角色表并锁定身份生成视频
- 可通过 ComfyUI Manager 以 Git URL 一键安装

## 适用场景

- 在 ComfyUI 工作流里用文本描述生成视频
- 把静态参考图动起来生成视频
- 跨多个生成保持角色形象一致
- 续写延长已生成的视频片段

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L6: > **Seedance 2.5 ComfyUI and Seedance 2.0 custom nodes** — generate ByteDance Seedance videos directly inside ComfyU
> L19: **This repo:** ComfyUI nodes and workflows for Seedance 2.0, 2.5 and 2 Mini.
> L60: Seedance 2.0 is ByteDance's latest video generation model, capable of producing high-quality, photorealistic videos

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/seedance2-comfyui 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-11-20 50 → 2026-12-19 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8a8c0d66c4b5` · [字段定义](../../DATASET.md)*
