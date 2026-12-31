# Anil-matcha/seedance2.5-comfyui

⭐ 17 · Python · 推送 2026-12-18 · [GitHub](https://github.com/Anil-matcha/seedance2.5-comfyui) · 个人维护

**ComfyUI 节点包：通过 MuAPI 调用 Seedance 视频生成**

面向 ComfyUI 用户的 Seedance 2.5 自定义节点与工作流集合，通过 MuAPI 平台接入字节跳动的视频生成 API。提供文生视频、图生视频、首尾帧插值、Omni Reference（最多 20 图/6 视频/6 音频参考）、角色一致性表与视频续写等节点，输出 480p/720p 视频。安装方式为复制目录到 ComfyUI/custom_nodes 后 pip 安装依赖，API key 可通过节点、环境变量或 MuAPI CLI 配置。生成在云端完成，本地无需 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个 ComfyUI 节点：文生视频、图生视频、首尾帧、Omni Reference、角色一致性、视频续写
- 云端 API 调用（MuAPI），README 指出可在无 GPU 环境运行
- 支持 720p/480p、4-30 秒时长、可选音频与固定镜头参数
- API key 三种配置方式：节点字段、环境变量、~/.muapi/config.json

## 适用场景

- 在 ComfyUI 中用文本或图片生成 Seedance 视频
- 用多张参考图保持角色跨视频一致
- 在两帧之间插值生成过渡视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L6: ComfyUI custom nodes for the Seedance 2.5 API, delivered through MuAPI.
> L50: |Text-to-Video|Generates a 720p or 480p clip from a prompt.|
> L146: Python 3.8+, `requests`, `Pillow`, `numpy`, and `opencv-python`. ComfyUI supplies the installed PyTorch runtime us

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/seedance2.5-comfyui 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-20", "2026-12-31"]
    y-axis "stars" 16 --> 19
    line [18, 17, 17]
```

2026-12-01 18 → 2026-12-31 17（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `14d8178c9aa8` · [字段定义](../../DATASET.md)*
