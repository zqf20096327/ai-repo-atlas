# igorls/comfyui-h3-editor

⭐ 150 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/igorls/comfyui-h3-editor) · [官网](https://igorls.github.io/comfyui-h3-editor/) · 个人维护

**ComfyUI 内的 MiniMax H3 时间线视频编辑器**

作为 ComfyUI 自定义节点运行的时间线视频编辑器：用户以文字描述镜头生成视频与同步音频，在本机 GPU 渲染，并进行时间线剪辑（裁剪、拼接、变速、导出 MP4/WebM）。支持最多 8 个参考图的演员目录、30 秒动作迁移、游戏精灵图工作区、15 个内置模型配置（含 GGUF 权重与更小文本编码器）。提供 HTTP API、agent skill 与零依赖 Python 客户端供自动化。需 ComfyUI 0.43+，初始模型约 55 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 镜头描述生成视频+同步音频，时间线剪辑并导出 MP4/Transparent WebM
- 演员目录支持最多 8 张参考图、声音与 @Name 自动关联
- 15 个内置 H3 模型配置，支持 GGUF 权重与 4B/8B 文本编码器适配 16-24 GB 显存
- 提供 agent skill、零依赖 Python 客户端与完整 HTTP API

## 适用场景

- 在 ComfyUI 中通过文字描述生成并剪辑带声音的短片
- 做角色一致的多镜头视频或动作迁移
- 为游戏制作 4/8 方向精灵动画与图集
- 通过 HTTP API 让 agent 自动化操作编辑器

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: **A timeline video editor for MiniMax H3, built right inside ComfyUI.**
> L40: - **Vision AI writer** — draft or rewrite shots from your cast and reference images via local ComfyUI, OpenAI-compa
> L41: - **Agent-ready API** — automate the entire editor over HTTP with the included skill and zero-dependency Python cli

## 星数曲线

```mermaid
xychart-beta
    title "igorls/comfyui-h3-editor 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 113 --> 153
    line [116, 120, 122, 123, 124, 127, 128, 129, 130, 129, 131, 135, 137, 138, 140, 142, 143, 145, 148, 149, 150, 150]
```

2026-11-27 116 → 2026-12-26 150（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2705344652fb` · [字段定义](../../DATASET.md)*
