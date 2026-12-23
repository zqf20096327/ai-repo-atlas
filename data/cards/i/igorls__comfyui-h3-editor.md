# igorls/comfyui-h3-editor

⭐ 148 · Python · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/igorls/comfyui-h3-editor) · [官网](https://igorls.github.io/comfyui-h3-editor/) · 个人维护

**ComfyUI 内的 MiniMax H3 时间线视频编辑器，用分镜文案生成成片**

作为 ComfyUI 自定义节点运行的时间线视频编辑器：用分镜描述替代手工连线节点图，在本机 GPU 上渲染画面与同步音频，提供时间线剪辑（修剪/分割/变速/裁切）、镜头无缝接续、最高 1920px 的定稿输出与 MP4/Transparent WebM 导出。角色目录支持最多 8 张参考图与语音的复用，另有运动迁移、游戏精灵工作区、视觉 AI 写手与 Agent HTTP API。模型下载约 55 GB；要求 ComfyUI 0.43+，16–24 GB 显存可换用 GGUF 量化权重。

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

- 分镜文案驱动的完整时间线剪辑与导出（MP4/Transparent WebM）
- 角色目录 @Name 关联：最多 8 张参考图加语音，跨镜头复用
- 内置 13 个 H3 checkpoint 档案，支持 GGUF 权重、LoRA 与模型补丁
- Agent skill 加零依赖 Python 客户端，经 HTTP API 自动化整个编辑器

## 适用场景

- 用文字分镜在本机 GPU 上生成并剪辑短片
- 把演员表演迁移到新场景或做姿势编排
- 制作四方向/八方向游戏精灵动画图集
- 让 Agent 通过 HTTP API 自动批量产出视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: **A timeline video editor for MiniMax H3, built right inside ComfyUI.**
> L40: - **Vision AI writer** — draft or rewrite shots from your cast and reference images via local ComfyUI, OpenAI-compa
> L41: - **Agent-ready API** — automate the entire editor over HTTP with the included skill and zero-dependency Python cli

## 星数曲线

```mermaid
xychart-beta
    title "igorls/comfyui-h3-editor 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 107 --> 151
    line [110, 111, 115, 116, 120, 122, 123, 124, 127, 128, 129, 130, 129, 131, 135, 137, 138, 140, 142, 143, 145, 148, 148]
```

2026-11-24 110 → 2026-12-23 148（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2e400a217b68` · [字段定义](../../DATASET.md)*
