# Anil-matcha/magi-2-comfyui

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Anil-matcha/magi-2-comfyui) · [官网](https://muapi.ai/magi-2) · 个人维护

**ComfyUI 自定义节点：无需 GPU 调用 Magi 2 视频生成 API**

通过 MuAPI 接入 Magi 2 模型的 ComfyUI 自定义节点集，提供文生视频、图生视频、参考视频生成三类节点（各含普通与 Spicy 版本）以及保存视频节点，输出 540p/720p/1080p、4-30 秒、带生成音频的视频，全部调用云端 API、本地无需 GPU。使用需获取 muapi.ai 的 API key，可用节点、环境变量或 MuAPI CLI 配置。安装为 git clone 到 ComfyUI/custom_nodes 后 pip 安装依赖，重启 ComfyUI 并加载示例 JSON。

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

- 8 个 ComfyUI 节点覆盖文生/图生/参考视频及保存
- 云端 API 调用，本地无需 GPU
- 分辨率可选 540p/720p/1080p，4-30 秒片段
- Endpoint ID 可通过环境变量覆盖

## 适用场景

- 在 ComfyUI 工作流中生成带音频的视频片段
- 无 GPU 的机器上进行图生视频创作

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: ComfyUI custom nodes for the **Magi 2 API** via MuAPI: text-to-video, image-to-video and reference-to-video with no 
> L15: |🌱 Magi 2 Text-to-Video|`magi-2-text-to-video`|

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/magi-2-comfyui 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `cc2116f04231` · [字段定义](../../DATASET.md)*
