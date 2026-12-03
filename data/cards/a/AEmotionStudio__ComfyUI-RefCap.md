# AEmotionStudio/ComfyUI-RefCap

⭐ 6 · Python · GPL-3.0 · 推送 2026-10-18 · [GitHub](https://github.com/AEmotionStudio/ComfyUI-RefCap) · [官网](https://aemotionstudio.org/) · 组织维护

**给 ComfyUI 用户的 MiniMax H3 参考引用捕获与复放插件**

一个 ComfyUI 自定义节点集，用于把 MiniMax H3 Reference to Video 的图像参考（latents、像素、可选文本编码行）捕获为单个 .safetensors 文件，之后在任意镜头中复放该参考条件，跳过照片加载、缩放与 VAE 编码。支持多视角视图集、多角色/场景的 Pack 链、单照片经轨道渲染生成 turnaround。提供 16 个示例工作流。需已装 ComfyUI 与 MiniMax H3 模型文件，节点本身无需额外 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捕获参考为单个文件并在任意镜头中复放，条件与原生参考节点一致
- 视图集按拍摄角度选取最近视角，最多携带 3 段带音轨的片段与 3 条音频参考
- 多 RefCap Pack 链支持两角色加一场景同镜头，附缩略图选择器
- 16 个示例工作流收录在 ComfyUI 模板浏览器中

## 适用场景

- 为角色拍一次参考照片后在各镜头中保持形象一致
- 从一张照片生成角色的多视角 turnaround RefCap
- 多个角色与场景在同一段生成中组合使用
- 用已存片段作为动作或镜头移动的参考

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Reference capture for MiniMax H3: one file per character, object or place that replays H3's reference conditioning
> L27: **H3 RefCap Replay** hands the model exactly what *MiniMax H3 Reference to Video* makes from the original photos: i
> L60: - **ComfyUI** with the core MiniMax H3 nodes (tested on 0.41.0)

## 星数曲线

```mermaid
xychart-beta
    title "AEmotionStudio/ComfyUI-RefCap 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 4 --> 7
    line [5, 6]
```

2026-12-02 5 → 2026-12-03 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `e0f066e8c2dd` · [字段定义](../../DATASET.md)*
