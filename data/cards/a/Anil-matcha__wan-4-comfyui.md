# Anil-matcha/wan-4-comfyui

⭐ 3 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Anil-matcha/wan-4-comfyui) · [官网](https://muapi.ai/wan-4) · 个人维护

**ComfyUI 节点：经 Muapi 调用 Wan 生成文/图/参考转视频**

面向 ComfyUI 用户的自定义节点集，通过 Muapi 的 Wan 3.0 端点生成视频。提供四个节点：API Key 存储、文本转视频（480p–1080p、2–30 秒、可带音频）、图片转视频（可选末帧）、参考转视频（最多 10 图/5 视频/5 音频），以及保存视频节点。请求为异步提交后轮询。Wan 4.0 仅为待确认观察项，WAN_MODEL 环境变量可配置模型 slug 前缀以便未来切换。需自备 ComfyUI 环境与 Muapi API key。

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

- 三种生成模式：text-to-video、image-to-video、reference-to-video
- 异步工作流：提交任务、轮询结果、下载视频并解码首帧
- API key 支持节点字段、环境变量、Muapi CLI 或 ~/.muapi/config.json 四种配置方式
- 模型 slug 前缀可经 WAN_MODEL 环境变量配置

## 适用场景

- 在 ComfyUI 工作流里从文本提示生成带音频的视频
- 把图片动画化或用参考图/视频/音频引导生成视频
- Muapi 未来发布 Wan 4.0 端点后切换 slug 使用

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: ComfyUI custom nodes for Wan video generation through Muapi. Add one API Key node, connect it to a generation node, 
> L29: |Wan Text-to-Video (Wan 3.0 live, 4.0-ready)|Generates a 480p–1080p clip with synchronized audio from a text prompt
> L36: Copy this directory into `ComfyUI/custom_nodes/wan-4-comfyui`, then install the Python dependencies in the environm

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/wan-4-comfyui 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `fcc2a8b39b72` · [字段定义](../../DATASET.md)*
