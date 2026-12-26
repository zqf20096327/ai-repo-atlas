# Anil-matcha/seedance2-comfyui

⭐ 50 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Anil-matcha/seedance2-comfyui) · [官网](https://muapi.ai/playground/seedance-2.0-mini-image-to-video) · 个人维护

**ComfyUI 节点包：在 ComfyUI 内调用 MuAPI 生成 Seedance 视频**

为 ComfyUI 提供的 Seedance 2.0 与 Seedance 2 Mini 自定义节点集，通过 muapi.ai API 调用 ByteDance 视频生成模型。提供 API Key、文生视频、图生视频（最多 9 张参考图）、Omni Reference 多模态参考（图/视频/音频）、一致角色表生成与角色视频、视频续写、视频保存共 10 个节点。本仓库仅覆盖 2.0/2 Mini；2.5 由独立配套包提供，3.0 尚未上线。需注册 muapi.ai 获取 API key，MIT 许可。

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

- 10 个 ComfyUI 节点覆盖 T2V/I2V/Omni Reference/一致角色/续写
- Omni Reference 支持图、视频、音频多模态输入（@imageN/@videoN/@audioN 引用）
- 一致角色：生成 4K 角色表并经 sheet_image 或 @character:id 贯穿生成
- API key 可经 Key 节点、留空读配置文件或 MuAPI CLI 三种方式提供

## 适用场景

- 在 ComfyUI 工作流里用文字提示生成 Seedance 视频
- 用参考图生成动画视频或保持角色一致性的多镜头视频
- 续写已生成的 Seedance 视频片段

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L6: > **Seedance 2.5 ComfyUI and Seedance 2.0 custom nodes** — generate ByteDance Seedance videos directly inside ComfyU
> L74: |🌱 Seedance 2.0 Text-to-Video|Generate video from a text prompt|
> L100: 1. Sign up at muapi.ai and go to **Dashboard → API Keys → Create Key**

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/seedance2-comfyui 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-11-27 50 → 2026-12-26 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `afd2da187ba0` · [字段定义](../../DATASET.md)*
