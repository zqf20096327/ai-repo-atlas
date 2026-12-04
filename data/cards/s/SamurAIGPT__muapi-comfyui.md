# SamurAIGPT/muapi-comfyui

⭐ 87 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/SamurAIGPT/muapi-comfyui) · [官网](https://muapi.ai/playground/nano-banana) · 组织维护

**ComfyUI 节点包：经 MuAPI API 调用 Seedance/Wan 等视频生成模型**

面向 ComfyUI 用户的自定义节点集合，共 12 个节点，通过 MuAPI 聚合 API 的单一 key 调用 600+ 图像、视频、音频与增强模型；覆盖文本/图像到视频、图像增强、视频编辑、口型同步、音乐生成等，并提供通用节点以 raw JSON 调用任意 MuAPI 端点。其中 Spicy 类路由（Seedance 2/2.5、Wan 3.0、MiniMax H3）为放宽审核路由，README 注明仍受 Provider 条款约束。安装走 ComfyUI Manager 或 git clone；Save Video 节点仅接受 cdn.muapi.ai 的 HTTPS URL 以限制写入范围。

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

- 12 个 ComfyUI 节点，单一 API key 调用 MuAPI 600+ 模型
- 通用节点可用 raw JSON 调用任意 MuAPI 端点，支持 __file_1__ 占位自动上传
- Save Video 节点限制仅接受 cdn.muapi.ai HTTPS URL，输出路径限定在 ComfyUI 输出目录
- Spicy 路由（Seedance 2/2.5、Wan 3.0、MiniMax H3）为放宽审核而非无规则服务

## 适用场景

- 在 ComfyUI 工作流中经 API 生成 Seedance/Wan/Kling 视频
- 批量做图像增强（放大、去背景、风格化、擦除对象）
- 视频生成后接续口型同步、延长、编辑等处理

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L4: > Run 600+ state-of-the-art AI models inside ComfyUI with a single API key.
> L35: |🎬 MuAPI Text-to-Video|🎬 MuAPI|Seedance, Kling, Veo3, Wan, HunyuanVideo, Grok …|
> L92: The generic MuAPI generation node can call available **Spicy** routes for Seedance 2, Seedance 2.5, Wan 3.0, and Mi

## 星数曲线

```mermaid
xychart-beta
    title "SamurAIGPT/muapi-comfyui 星数(近 11 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-19", "2026-11-20", "2026-11-22", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 79 --> 88
    line [80, 81, 80, 81, 82, 83, 84, 85, 86, 87, 87]
```

2026-11-01 80 → 2026-12-04 87（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `15afebbaeeaa` · [字段定义](../../DATASET.md)*
